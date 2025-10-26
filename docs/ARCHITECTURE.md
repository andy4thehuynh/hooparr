# Hooparr Architecture

## Overview
Hooparr uses a modular architecture with the Adapter Pattern for data sources, Service Objects for business logic, and aggressive caching for performance.

## Core Principles

### 1. Adapter Pattern
Swap data providers without changing application code. Each adapter implements a standard interface.

**Benefits:**
- Switch from NBA.com CDN → Sportradar by changing ENV var
- Test with mock adapters
- Add new data sources easily

### 2. Service Objects
Keep controllers thin. All business logic lives in service objects.

**Pattern:**
```ruby
# Controller
def show
  @score = LiveGameService.new.current_score(params[:id])
end

# Service handles logic + caching
class LiveGameService
  def current_score(game_id)
    Rails.cache.fetch("score:#{game_id}", expires_in: 30.seconds) do
      @provider.fetch_live_score(game_id)
    end
  end
end
```

### 3. Caching Strategy
Aggressive caching with TTLs based on data freshness needs.

**TTL Guidelines:**
- Live scores: 30 seconds
- Player stats during games: 60 seconds
- Rosters: 5 minutes
- Standings: 5 minutes
- League info: 1 hour

---

## System Architecture

```
┌─────────────────────────────────────────────────┐
│              Mobile Browser / PWA               │
│           (Turbo Native Wrapper)                │
└──────────────────┬──────────────────────────────┘
                   │ HTTPS
                   ▼
┌─────────────────────────────────────────────────┐
│         Rails Application (Hooparr)             │
│  ┌──────────────────────────────────────────┐  │
│  │         Controllers (Thin)               │  │
│  └────────────┬─────────────────────────────┘  │
│               ▼                                 │
│  ┌──────────────────────────────────────────┐  │
│  │      Service Layer (Business Logic)      │  │
│  │  - LiveGameService                       │  │
│  │  - FantasyLeagueService                  │  │
│  └────┬─────────────────────┬────────────────┘  │
│       │                     │                    │
│       ▼                     ▼                    │
│  ┌─────────────┐    ┌──────────────────┐       │
│  │  Adapter    │    │   Couchbase      │       │
│  │  Factory    │    │   Service        │       │
│  └──┬──────┬───┘    └──────────────────┘       │
│     │      │                                     │
└─────┼──────┼─────────────────────────────────────┘
      │      │
      ▼      ▼
┌──────────┐ ┌──────────────┐
│Basketball│ │Fantasy Data  │
│Data      │ │Adapters      │
│Adapters  │ │              │
└────┬─────┘ └──────┬───────┘
     │              │
     ▼              ▼
┌─────────┐   ┌──────────┐
│NBA.com  │   │ESPN API  │
│CDN      │   │          │
└─────────┘   └──────────┘
```

---

## Data Flow

### Example: User Views Live Score

1. **Request**: User opens game page
2. **Controller**: `GamesController#show` receives request
3. **Service**: Calls `LiveGameService.new.current_score(game_id)`
4. **Cache Check**: Service checks Couchbase cache
   - **Cache Hit**: Return cached data (30 sec old max)
   - **Cache Miss**: Continue to adapter
5. **Adapter**: `BasketballData::NbaCdnAdapter.fetch_live_score(game_id)`
6. **External API**: Adapter calls NBA.com CDN
7. **Normalize**: Adapter normalizes response to standard format
8. **Cache Write**: Service writes to Couchbase (30 sec TTL)
9. **Response**: Controller renders view with data
10. **Real-time**: Turbo Stream pushes updates every 30 sec

---

## Adapter Pattern Implementation

### Base Adapter Interface

```ruby
# app/services/basketball_data/base_adapter.rb
module BasketballData
  class BaseAdapter
    def fetch_live_score(game_id)
      raise NotImplementedError
    end

    def fetch_play_by_play(game_id)
      raise NotImplementedError
    end

    def fetch_player_stats(game_id, player_id)
      raise NotImplementedError
    end

    def fetch_todays_games
      raise NotImplementedError
    end

    private

    def normalize_response(raw_data)
      # Subclass implements
    end
  end
end
```

### Concrete Adapter

```ruby
# app/services/basketball_data/nba_cdn_adapter.rb
module BasketballData
  class NbaCdnAdapter < BaseAdapter
    BASE_URL = 'https://cdn.nba.com/static/json/liveData'

    def fetch_live_score(game_id)
      response = HTTParty.get("#{BASE_URL}/scoreboard/todaysScoreboard_00.json")
      game = extract_game(response, game_id)
      normalize_live_score(game)
    end

    private

    def normalize_live_score(game_data)
      {
        game_id: game_data['gameId'],
        status: game_data['gameStatus'],
        home_score: game_data['homeTeam']['score'],
        away_score: game_data['awayTeam']['score']
        # ... standardized format
      }
    end
  end
end
```

### Factory Pattern

```ruby
# app/services/basketball_data/provider_factory.rb
module BasketballData
  class ProviderFactory
    def self.build(provider_name = nil)
      provider_name ||= ENV.fetch('BASKETBALL_DATA_PROVIDER', 'nba_cdn')

      case provider_name.to_s
      when 'nba_cdn'
        NbaCdnAdapter.new
      when 'sportradar'
        SportradarAdapter.new
      else
        raise ArgumentError, "Unknown provider: #{provider_name}"
      end
    end
  end
end
```

---

## Service Layer

### Service Object Structure

```ruby
# app/services/live_game_service.rb
class LiveGameService
  def initialize(provider: nil)
    @provider = BasketballData::ProviderFactory.build(provider)
  end

  def current_score(game_id)
    Rails.cache.fetch("live_score:#{game_id}", expires_in: 30.seconds) do
      @provider.fetch_live_score(game_id)
    end
  end

  def todays_schedule
    Rails.cache.fetch("todays_games", expires_in: 5.minutes) do
      @provider.fetch_todays_games
    end
  end
end
```

### Service Benefits
- Testable (mock providers)
- Reusable across controllers
- Centralized caching logic
- Easy to add features

---

## Data Models

### Using Couchbase as Database

**Approach**: Plain Ruby objects with Couchbase persistence (no ActiveRecord)

```ruby
# app/models/league.rb
class League
  include ActiveModel::Model

  attr_accessor :league_id, :name, :season, :current_matchup_period

  def save
    CouchbaseService.upsert(document_key, to_document)
  end

  def self.find(league_id)
    doc = CouchbaseService.get("league::#{league_id}")
    new(doc) if doc
  end

  private

  def document_key
    "league::#{league_id}"
  end

  def to_document
    {
      league_id: league_id,
      name: name,
      season: season,
      type: 'league',
      updated_at: Time.current
    }
  end
end
```

### Key Naming Convention

Use hierarchical keys with double colons:
```
league::12345
team::67890
player::11223
game::2024-10-26-LAL-BOS
```

### Document Types

All documents include a `type` field for N1QL queries:
```json
{
  "type": "league",
  "league_id": 12345,
  "name": "Hoopers League"
}
```

---

## Caching Architecture

### Three-Layer Cache Strategy

**1. Couchbase Application Cache (Primary)**
- Lives in `hooparr_cache` bucket
- TTLs: 30 sec - 1 hour
- Used via `Rails.cache` API

**2. Couchbase Persistent Data**
- Lives in `hooparr` bucket  
- No TTL (permanent)
- Leagues, teams, users

**3. HTTP Response Cache (Future)**
- Cloudflare or CDN
- For static assets

### Cache Key Patterns

```ruby
# Live data (short TTL)
"live_score:#{game_id}"              # 30 sec
"player_stats:#{game_id}:#{player}"  # 60 sec

# League data (medium TTL)
"roster:#{league_id}:#{team_id}"     # 5 min
"standings:#{league_id}"              # 5 min
"transactions:#{league_id}"           # 5 min

# Stable data (long TTL)
"league_info:#{league_id}"            # 1 hour
"player_profile:#{player_id}"         # 1 hour
```

### Cache Invalidation

**Time-based (preferred)**: Let TTLs expire naturally

**Event-based (when needed)**:
```ruby
# User makes roster change
Rails.cache.delete("roster:#{league_id}:#{team_id}")

# Game finishes
Rails.cache.delete("live_score:#{game_id}")
```

---

## Background Jobs

### Job Architecture

```ruby
# app/jobs/update_live_scores_job.rb
class UpdateLiveScoresJob < ApplicationJob
  queue_as :default

  def perform
    active_games = Game.where(status: 'live')
    game_service = LiveGameService.new

    active_games.each do |game|
      score_data = game_service.current_score(game.nba_game_id)
      next unless score_data

      game.update_from_api(score_data)
      broadcast_update(game)
    end
  end

  private

  def broadcast_update(game)
    Turbo::StreamsChannel.broadcast_replace_to(
      "game_#{game.id}",
      target: "game_#{game.id}_score",
      partial: "games/score_card",
      locals: { game: game }
    )
  end
end
```

### Job Schedule

```ruby
# config/initializers/sidekiq_scheduler.rb (if using sidekiq-scheduler)

# During games (active season)
UpdateLiveScoresJob.perform_every(30.seconds)

# Always running
SyncLeagueDataJob.perform_every(5.minutes)
CheckInjuriesJob.perform_every(10.minutes)
FetchDailyScheduleJob.perform_at('6:00 AM')
```

---

## Real-Time Updates

### Turbo Streams Architecture

**1. Server-Side Broadcasting**
```ruby
# From background job
Turbo::StreamsChannel.broadcast_replace_to(
  "game_#{game.id}",           # Channel name
  target: "game_#{game.id}_score",  # DOM ID to replace
  partial: "games/score_card",      # Partial to render
  locals: { game: game }
)
```

**2. Client-Side Subscription**
```erb
<!-- app/views/games/show.html.erb -->
<%= turbo_stream_from "game_#{@game.id}" %>

<div id="game_<%= @game.id %>_score">
  <%= render 'games/score_card', game: @game %>
</div>
```

**3. Auto-Update Flow**
1. Background job runs every 30 sec
2. Fetches new score from API
3. Broadcasts Turbo Stream
4. All connected clients update instantly
5. No page refresh needed

---

## Error Handling

### Graceful Degradation

```ruby
def current_score(game_id)
  Rails.cache.fetch("live_score:#{game_id}", expires_in: 30.seconds) do
    @provider.fetch_live_score(game_id)
  end
rescue StandardError => e
  Rails.logger.error("Score fetch failed: #{e.message}")
  
  # Return stale cache if available
  Rails.cache.read("live_score:#{game_id}") || default_score(game_id)
end

def default_score(game_id)
  { game_id: game_id, status: 'unavailable', error: true }
end
```

### Retry Strategy

```ruby
# app/jobs/update_live_scores_job.rb
class UpdateLiveScoresJob < ApplicationJob
  retry_on StandardError, wait: 1.minute, attempts: 3

  def perform
    # ... job logic
  end
end
```

---

## Security Considerations

### API Keys
- Store in ENV variables
- Never commit to git
- Use different keys per environment

### Rate Limiting
```ruby
# app/services/basketball_data/nba_cdn_adapter.rb
def fetch_with_rate_limit
  rate_limiter = RateLimiter.new('nba_cdn', limit: 100, period: 1.minute)
  
  rate_limiter.within_limit do
    HTTParty.get(url)
  end
end
```

### Input Validation
```ruby
def fetch_live_score(game_id)
  raise ArgumentError, "Invalid game_id" unless game_id.match?(/^\d{10}$/)
  # ... fetch logic
end
```

---

## Testing Strategy

### Unit Tests (Service Layer)
```ruby
RSpec.describe LiveGameService do
  let(:mock_adapter) { instance_double(BasketballData::NbaCdnAdapter) }
  let(:service) { described_class.new(provider: mock_adapter) }

  it 'caches scores with 30 second TTL' do
    allow(mock_adapter).to receive(:fetch_live_score).and_return(score_data)
    
    expect(Rails.cache).to receive(:fetch)
      .with("live_score:123", expires_in: 30.seconds)
    
    service.current_score("123")
  end
end
```

### Integration Tests (Adapters)
```ruby
RSpec.describe BasketballData::NbaCdnAdapter do
  it 'normalizes NBA.com response correctly' do
    VCR.use_cassette('nba_cdn_score') do
      result = subject.fetch_live_score("0022400123")
      
      expect(result).to include(
        game_id: "0022400123",
        home_score: Integer,
        away_score: Integer
      )
    end
  end
end
```

---

## Performance Optimization

### N+1 Query Prevention
```ruby
# Bad: N+1 queries
teams.each do |team|
  team.roster.each { |player| player.stats }
end

# Good: Batch fetch
player_ids = teams.flat_map { |t| t.roster.map(&:id) }
stats = Player.batch_stats(player_ids)
```

### Couchbase Batch Operations
```ruby
# Fetch multiple documents at once
keys = ["team::1", "team::2", "team::3"]
results = CouchbaseService.get_multi(keys)
```

### Database Indexes
```sql
-- N1QL indexes for fast queries
CREATE INDEX idx_type ON `hooparr`(type);
CREATE INDEX idx_league_teams ON `hooparr`(league_id) WHERE type = 'team';
```

---

## Monitoring & Observability

### Key Metrics to Track
- Cache hit rate (target: >80%)
- API response times
- Background job queue depth
- Error rates by endpoint
- Active users during games

### Logging
```ruby
# app/services/live_game_service.rb
def current_score(game_id)
  start_time = Time.current
  
  result = Rails.cache.fetch("live_score:#{game_id}", expires_in: 30.seconds) do
    @provider.fetch_live_score(game_id)
  end
  
  duration = Time.current - start_time
  Rails.logger.info("Score fetch: game=#{game_id} duration=#{duration}ms cached=#{result.present?}")
  
  result
end
```

---

## Scalability Considerations

### Current Architecture (13 users)
- Single Couchbase free tier node
- Single Rails server
- Sidekiq on same server

### Future Scaling (1000+ users)
- Couchbase cluster with replication
- Multiple Rails app servers (load balanced)
- Separate Sidekiq worker servers
- CDN for static assets
- Redis for Action Cable (separate from Couchbase)

### Bottleneck Analysis
1. **API rate limits** - Main constraint
2. **Couchbase queries** - Add indexes as needed
3. **Background jobs** - Scale Sidekiq workers
4. **Real-time connections** - Scale Action Cable
