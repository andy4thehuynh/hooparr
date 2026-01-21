# Hooparr Development Plan

A comprehensive plan for building an ESPN Fantasy Basketball companion app with mobile-first design using Rails 8, Hotwire Native, and modern best practices.

---

## Project Goals

1. **Mobile-First Experience** - Hotwire Native integration for iOS/Android wrapper apps
2. **Real-Time Updates** - Live scores and stats via Turbo Streams
3. **ESPN Integration** - Sync fantasy league data from ESPN Fantasy API
4. **Live NBA Data** - Real-time scores from NBA.com CDN
5. **Offline Capability** - PWA support for basic offline functionality

---

## Development Phases Overview

| Phase | Focus | Duration | Checkpoint |
|-------|-------|----------|------------|
| 0 | Foundation & Testing Setup | 2-3 days | RSpec green, CI passing |
| 1 | Data Layer & Adapters | 4-5 days | API data fetching works |
| 2 | Core Models & Caching | 3-4 days | Data persists to Couchbase |
| 3 | Background Jobs | 2-3 days | Scheduled jobs running |
| 4 | Controllers & Routes | 3-4 days | All endpoints respond |
| 5 | Views & Mobile UI | 5-6 days | Mobile UI complete |
| 6 | Real-Time Updates | 3-4 days | Live updates working |
| 7 | Hotwire Native | 3-4 days | Native app shell working |
| 8 | Polish & Deploy | 3-4 days | Production ready |

**Total: ~4-5 weeks**

---

## Phase 0: Foundation & Testing Setup

### Objective
Set up RSpec, configure test helpers, and establish CI pipeline.

### Tasks

#### 0.1 RSpec Installation & Configuration
- [ ] Add RSpec gems to Gemfile (rspec-rails, factory_bot_rails, faker, webmock, vcr)
- [ ] Run `rails generate rspec:install`
- [ ] Configure `spec/rails_helper.rb` with proper settings
- [ ] Configure `spec/spec_helper.rb`
- [ ] Create `spec/support/` directory structure

**Test:** `bundle exec rspec` runs with 0 examples, 0 failures

#### 0.2 VCR Setup for API Mocking
- [ ] Create `spec/support/vcr.rb` configuration
- [ ] Create `spec/cassettes/` directory
- [ ] Configure VCR to record ESPN and NBA API responses
- [ ] Add sensitive data filtering (cookies, tokens)

**Test:** VCR records and replays HTTP requests

#### 0.3 Factory Bot Setup
- [ ] Create `spec/support/factory_bot.rb`
- [ ] Configure Factory Bot for plain Ruby objects (not ActiveRecord)
- [ ] Create base factory helpers

**Test:** Factories can be built in specs

#### 0.4 CI Pipeline
- [ ] Create `.github/workflows/ci.yml`
- [ ] Configure RSpec, RuboCop, Brakeman steps
- [ ] Add Couchbase service container for integration tests
- [ ] Configure test caching

**Test:** CI passes on push to branch

#### 0.5 Environment Configuration
- [ ] Create `.env.example` with all required variables
- [ ] Create `.env.test` for test environment
- [ ] Configure `config/credentials.yml.enc` structure
- [ ] Document environment setup

**Test:** App boots in all environments

### Checkpoint 0: Green CI
- [ ] `bundle exec rspec` passes
- [ ] `bundle exec rubocop` passes
- [ ] `bundle exec brakeman -q` passes
- [ ] GitHub Actions CI green

---

## Phase 1: Data Layer & Adapters

### Objective
Implement adapter pattern for ESPN Fantasy API and NBA.com CDN with full test coverage.

### Tasks

#### 1.1 Base Adapter Interface
- [ ] Create `app/services/adapters/base_adapter.rb`
- [ ] Define interface methods (fetch, parse, cache_key)
- [ ] Create custom error classes (`AdapterError`, `RateLimitError`, `AuthenticationError`)
- [ ] Write specs for interface contract

**Test:** `spec/services/adapters/base_adapter_spec.rb`

#### 1.2 NBA.com CDN Adapter
- [ ] Create `app/services/adapters/nba_cdn_adapter.rb`
- [ ] Implement `#fetch_scoreboard` - today's games
- [ ] Implement `#fetch_boxscore(game_id)` - game details
- [ ] Implement `#fetch_play_by_play(game_id)` - live plays
- [ ] Implement `#fetch_player_stats(player_id)` - player data
- [ ] Handle rate limiting (1 req/sec)
- [ ] Record VCR cassettes for all endpoints

**Test:** `spec/services/adapters/nba_cdn_adapter_spec.rb`
```ruby
describe NbaCdnAdapter do
  describe '#fetch_scoreboard' do
    it 'returns today\'s games'
    it 'handles empty game days'
    it 'raises AdapterError on network failure'
  end

  describe '#fetch_boxscore' do
    it 'returns game details with player stats'
    it 'handles game not found'
  end
end
```

#### 1.3 ESPN Fantasy Adapter
- [ ] Create `app/services/adapters/espn_fantasy_adapter.rb`
- [ ] Implement `#fetch_league(league_id)` - league info
- [ ] Implement `#fetch_team(league_id, team_id)` - team roster
- [ ] Implement `#fetch_matchup(league_id, matchup_id)` - current matchup
- [ ] Implement `#fetch_standings(league_id)` - league standings
- [ ] Implement `#fetch_transactions(league_id)` - recent transactions
- [ ] Handle authentication (SWID, espn_s2 cookies)
- [ ] Handle rate limiting and retries
- [ ] Record VCR cassettes (sanitize auth cookies)

**Test:** `spec/services/adapters/espn_fantasy_adapter_spec.rb`

#### 1.4 Adapter Factory
- [ ] Create `app/services/adapters/adapter_factory.rb`
- [ ] Implement provider selection via ENV
- [ ] Support multiple adapter types (basketball_data, fantasy_data)
- [ ] Add fallback adapter support

**Test:** `spec/services/adapters/adapter_factory_spec.rb`

#### 1.5 HTTP Client Wrapper
- [ ] Create `app/services/http_client.rb`
- [ ] Wrap HTTParty with consistent error handling
- [ ] Add request logging for debugging
- [ ] Implement exponential backoff for retries
- [ ] Add request timing metrics

**Test:** `spec/services/http_client_spec.rb`

### Checkpoint 1: Data Fetching Works
- [ ] Can fetch live scores from NBA.com
- [ ] Can fetch fantasy data from ESPN
- [ ] All adapter specs passing
- [ ] VCR cassettes recorded for offline testing

---

## Phase 2: Core Models & Caching

### Objective
Create domain models and implement Couchbase persistence with caching strategy.

### Tasks

#### 2.1 Couchbase Service
- [ ] Create `app/services/couchbase_service.rb`
- [ ] Implement connection pooling
- [ ] Implement `#get(key)`, `#set(key, value, ttl:)`, `#delete(key)`
- [ ] Implement `#get_multi(keys)` for batch operations
- [ ] Add document versioning support
- [ ] Create `config/initializers/couchbase.rb`

**Test:** `spec/services/couchbase_service_spec.rb`

#### 2.2 Cache Service
- [ ] Create `app/services/cache_service.rb`
- [ ] Implement TTL-based caching (30s, 60s, 5min, 1hr tiers)
- [ ] Implement cache warming
- [ ] Implement cache invalidation
- [ ] Add cache hit/miss metrics

**Test:** `spec/services/cache_service_spec.rb`

#### 2.3 League Model
- [ ] Create `app/models/league.rb`
- [ ] Define attributes (id, name, season, scoring_type, teams_count)
- [ ] Implement `#find(id)`, `#save`, `#update`
- [ ] Implement `#teams`, `#standings`
- [ ] Add validation

**Test:** `spec/models/league_spec.rb`

#### 2.4 Team Model
- [ ] Create `app/models/team.rb`
- [ ] Define attributes (id, league_id, name, owner, record, points)
- [ ] Implement `#roster`, `#current_matchup`
- [ ] Implement persistence methods

**Test:** `spec/models/team_spec.rb`

#### 2.5 Player Model
- [ ] Create `app/models/player.rb`
- [ ] Define attributes (id, name, team, position, status, stats)
- [ ] Implement ESPN-to-NBA ID mapping
- [ ] Implement `#current_game`, `#live_stats`

**Test:** `spec/models/player_spec.rb`

#### 2.6 Game Model
- [ ] Create `app/models/game.rb`
- [ ] Define attributes (id, home_team, away_team, status, score, clock)
- [ ] Implement `#live?`, `#final?`, `#upcoming?`
- [ ] Implement `#players_playing` for fantasy relevance

**Test:** `spec/models/game_spec.rb`

#### 2.7 Matchup Model
- [ ] Create `app/models/matchup.rb`
- [ ] Define attributes (id, league_id, home_team, away_team, week, scores)
- [ ] Implement `#projected_winner`, `#margin`

**Test:** `spec/models/matchup_spec.rb`

#### 2.8 Transaction Model
- [ ] Create `app/models/transaction.rb`
- [ ] Define attributes (id, league_id, type, team_id, player_id, timestamp)
- [ ] Support types: add, drop, trade, waiver

**Test:** `spec/models/transaction_spec.rb`

### Checkpoint 2: Data Persistence Works
- [ ] Models save to Couchbase
- [ ] Cache service working with TTLs
- [ ] All model specs passing
- [ ] Can round-trip data (fetch -> save -> retrieve)

---

## Phase 3: Background Jobs

### Objective
Implement Solid Queue jobs for data synchronization and live updates.

### Tasks

#### 3.1 Solid Queue Configuration
- [ ] Create `config/recurring.yml` for scheduled jobs
- [ ] Configure job priorities
- [ ] Set up error handling and retries
- [ ] Add job metrics/logging

**Test:** Jobs enqueue and execute

#### 3.2 Update Live Scores Job
- [ ] Create `app/jobs/update_live_scores_job.rb`
- [ ] Fetch scoreboard from NBA.com every 30 seconds
- [ ] Update game documents in Couchbase
- [ ] Broadcast updates via Turbo Streams
- [ ] Only run during game hours (optimize API calls)

**Test:** `spec/jobs/update_live_scores_job_spec.rb`
```ruby
describe UpdateLiveScoresJob do
  it 'fetches current scoreboard'
  it 'updates game records in cache'
  it 'broadcasts to turbo stream'
  it 'skips when no games active'
end
```

#### 3.3 Sync League Data Job
- [ ] Create `app/jobs/sync_league_data_job.rb`
- [ ] Sync rosters, standings, matchups every 5 minutes
- [ ] Handle ESPN authentication
- [ ] Broadcast roster changes

**Test:** `spec/jobs/sync_league_data_job_spec.rb`

#### 3.4 Fetch Daily Schedule Job
- [ ] Create `app/jobs/fetch_daily_schedule_job.rb`
- [ ] Run at 6 AM daily
- [ ] Cache today's game schedule
- [ ] Pre-warm player data for games

**Test:** `spec/jobs/fetch_daily_schedule_job_spec.rb`

#### 3.5 Sync Transactions Job
- [ ] Create `app/jobs/sync_transactions_job.rb`
- [ ] Poll ESPN for recent transactions every 15 minutes
- [ ] Store new transactions
- [ ] Broadcast to transaction feed

**Test:** `spec/jobs/sync_transactions_job_spec.rb`

### Checkpoint 3: Background Processing Works
- [ ] Jobs run on schedule via Solid Queue
- [ ] Data syncs automatically
- [ ] Can verify data freshness
- [ ] Job specs all passing

---

## Phase 4: Controllers & Routes

### Objective
Build RESTful API endpoints with proper error handling.

### Tasks

#### 4.1 Routes Configuration
- [ ] Define routes in `config/routes.rb`
- [ ] Add API namespace for future mobile API
- [ ] Add health check endpoint
- [ ] Configure Turbo Stream routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'home#index'

  resources :games, only: [:index, :show]
  resources :teams, only: [:show] do
    member { get :matchup }
  end
  resources :leagues, only: [:show] do
    member { get :standings }
  end
  resources :transactions, only: [:index]

  # Hotwire Native bridge
  get '/bridge', to: 'bridge#index'

  # Health check
  get '/health', to: proc { [200, {}, ['OK']] }
end
```

**Test:** `spec/routing/routes_spec.rb`

#### 4.2 Home Controller
- [ ] Create `app/controllers/home_controller.rb`
- [ ] Implement `#index` - dashboard with current matchup
- [ ] Load user's primary league and team
- [ ] Load current matchup data
- [ ] Load today's games featuring user's players

**Test:** `spec/requests/home_spec.rb`

#### 4.3 Games Controller
- [ ] Create `app/controllers/games_controller.rb`
- [ ] Implement `#index` - today's scoreboard
- [ ] Implement `#show` - game detail with boxscore
- [ ] Add Turbo Stream responses for live updates

**Test:** `spec/requests/games_spec.rb`

#### 4.4 Teams Controller
- [ ] Create `app/controllers/teams_controller.rb`
- [ ] Implement `#show` - team roster with live stats
- [ ] Implement `#matchup` - head-to-head matchup view
- [ ] Handle team not found errors

**Test:** `spec/requests/teams_spec.rb`

#### 4.5 Leagues Controller
- [ ] Create `app/controllers/leagues_controller.rb`
- [ ] Implement `#show` - league overview
- [ ] Implement `#standings` - full standings table
- [ ] Paginate standings if needed

**Test:** `spec/requests/leagues_spec.rb`

#### 4.6 Transactions Controller
- [ ] Create `app/controllers/transactions_controller.rb`
- [ ] Implement `#index` - recent transactions feed
- [ ] Filter by type, team, date range
- [ ] Paginate results

**Test:** `spec/requests/transactions_spec.rb`

#### 4.7 Error Handling
- [ ] Create `app/controllers/concerns/error_handling.rb`
- [ ] Handle `AdapterError` gracefully
- [ ] Return proper error pages/JSON
- [ ] Log errors for debugging

**Test:** `spec/controllers/concerns/error_handling_spec.rb`

### Checkpoint 4: API Endpoints Work
- [ ] All routes respond with correct status codes
- [ ] Controllers load data correctly
- [ ] Error handling works gracefully
- [ ] Request specs all passing

---

## Phase 5: Views & Mobile UI

### Objective
Build mobile-first responsive UI with daisyUI components.

### Tasks

#### 5.1 Frontend Dependencies
- [ ] Create `package.json` with daisyUI
- [ ] Create `tailwind.config.js` with daisyUI plugin
- [ ] Configure basketball-themed color palette
- [ ] Run `npm install`

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './app/views/**/*.erb',
    './app/helpers/**/*.rb',
    './app/javascript/**/*.js'
  ],
  theme: {
    extend: {
      colors: {
        court: '#C4A484',
        hardwood: '#8B4513',
      }
    }
  },
  plugins: [require('daisyui')],
  daisyui: {
    themes: ['light', 'dark', 'forest'],
  }
}
```

**Test:** Tailwind compiles without errors

#### 5.2 Layout & Navigation
- [ ] Update `app/views/layouts/application.html.erb`
- [ ] Create mobile bottom navigation bar
- [ ] Add pull-to-refresh support
- [ ] Create app shell with header
- [ ] Add theme toggle (light/dark)

**Test:** Visual inspection, responsive testing

#### 5.3 Component Partials
- [ ] Create `app/views/shared/_bottom_nav.html.erb`
- [ ] Create `app/views/shared/_header.html.erb`
- [ ] Create `app/views/shared/_loading.html.erb`
- [ ] Create `app/views/shared/_error.html.erb`

**Test:** Partials render correctly

#### 5.4 Home Dashboard Views
- [ ] Create `app/views/home/index.html.erb`
- [ ] Create `app/views/home/_matchup_card.html.erb`
- [ ] Create `app/views/home/_games_today.html.erb`
- [ ] Create `app/views/home/_quick_stats.html.erb`
- [ ] Style with daisyUI cards and stats

**Test:** `spec/views/home/index.html.erb_spec.rb`

#### 5.5 Games Views
- [ ] Create `app/views/games/index.html.erb` - scoreboard list
- [ ] Create `app/views/games/show.html.erb` - game detail
- [ ] Create `app/views/games/_game_card.html.erb`
- [ ] Create `app/views/games/_boxscore.html.erb`
- [ ] Create `app/views/games/_play_by_play.html.erb`
- [ ] Add live score indicators (pulsing dot)

**Test:** `spec/views/games/` view specs

#### 5.6 Team Views
- [ ] Create `app/views/teams/show.html.erb` - roster view
- [ ] Create `app/views/teams/matchup.html.erb` - matchup detail
- [ ] Create `app/views/teams/_player_card.html.erb`
- [ ] Create `app/views/teams/_roster_table.html.erb`
- [ ] Add player injury indicators
- [ ] Add live stats badges

**Test:** `spec/views/teams/` view specs

#### 5.7 League Views
- [ ] Create `app/views/leagues/show.html.erb`
- [ ] Create `app/views/leagues/standings.html.erb`
- [ ] Create `app/views/leagues/_standings_table.html.erb`
- [ ] Create `app/views/leagues/_team_row.html.erb`
- [ ] Sortable columns with Stimulus

**Test:** `spec/views/leagues/` view specs

#### 5.8 Transaction Views
- [ ] Create `app/views/transactions/index.html.erb`
- [ ] Create `app/views/transactions/_transaction_item.html.erb`
- [ ] Create `app/views/transactions/_filters.html.erb`
- [ ] Timeline-style feed layout
- [ ] Transaction type badges (add, drop, trade)

**Test:** `spec/views/transactions/` view specs

#### 5.9 Stimulus Controllers
- [ ] Create `app/javascript/controllers/theme_controller.js`
- [ ] Create `app/javascript/controllers/pull_to_refresh_controller.js`
- [ ] Create `app/javascript/controllers/live_indicator_controller.js`
- [ ] Create `app/javascript/controllers/sortable_table_controller.js`

**Test:** JavaScript unit tests or system tests

### Checkpoint 5: Mobile UI Complete
- [ ] All views render correctly
- [ ] Mobile responsive (375px - 428px)
- [ ] Dark/light theme works
- [ ] Bottom navigation functional
- [ ] All view specs passing

---

## Phase 6: Real-Time Updates

### Objective
Implement Turbo Streams for live score and stat updates.

### Tasks

#### 6.1 Action Cable Configuration
- [ ] Configure `config/cable.yml` for Solid Cable
- [ ] Create `app/channels/application_cable/connection.rb`
- [ ] Implement user identification (if needed)

**Test:** WebSocket connection establishes

#### 6.2 Scores Channel
- [ ] Create `app/channels/scores_channel.rb`
- [ ] Subscribe to live score updates
- [ ] Handle connection/disconnection

**Test:** `spec/channels/scores_channel_spec.rb`

#### 6.3 Matchup Channel
- [ ] Create `app/channels/matchup_channel.rb`
- [ ] Subscribe to specific matchup updates
- [ ] Broadcast roster changes

**Test:** `spec/channels/matchup_channel_spec.rb`

#### 6.4 Turbo Stream Broadcasting
- [ ] Add `turbo_stream_from` to views
- [ ] Broadcast from background jobs
- [ ] Create stream partials for updates
- [ ] Implement optimistic UI updates

```erb
<!-- app/views/games/index.html.erb -->
<%= turbo_stream_from "live_scores" %>

<div id="scoreboard">
  <%= render @games %>
</div>
```

**Test:** System tests with Capybara

#### 6.5 Live Update Partials
- [ ] Create `app/views/games/_game_card.turbo_stream.erb`
- [ ] Create `app/views/teams/_player_stats.turbo_stream.erb`
- [ ] Create `app/views/home/_matchup_score.turbo_stream.erb`

**Test:** Partials render and replace correctly

#### 6.6 Connection Status UI
- [ ] Create connection status indicator
- [ ] Handle reconnection gracefully
- [ ] Show "reconnecting..." state
- [ ] Fallback to polling if WebSocket fails

**Test:** Disconnect/reconnect scenarios

### Checkpoint 6: Real-Time Works
- [ ] Live scores update automatically
- [ ] Matchup scores update in real-time
- [ ] Connection status visible
- [ ] All channel specs passing
- [ ] System tests pass with live updates

---

## Phase 7: Hotwire Native Integration

### Objective
Optimize the web app for wrapping in native iOS/Android shells using Hotwire Native.

### Tasks

#### 7.1 Bridge Controller
- [ ] Create `app/controllers/bridge_controller.rb`
- [ ] Implement native bridge endpoints
- [ ] Handle path configuration
- [ ] Support native navigation events

**Test:** `spec/requests/bridge_spec.rb`

#### 7.2 Native Navigation Configuration
- [ ] Create `app/views/bridge/index.json.jbuilder`
- [ ] Define tab bar configuration
- [ ] Define navigation rules (push, modal, replace)
- [ ] Configure pull-to-refresh behavior

```json
{
  "tabs": [
    { "title": "Home", "path": "/", "icon": "house" },
    { "title": "Games", "path": "/games", "icon": "sportscourt" },
    { "title": "My Team", "path": "/teams/me", "icon": "person" },
    { "title": "League", "path": "/leagues/me", "icon": "trophy" }
  ],
  "rules": [
    { "patterns": ["/games/*"], "properties": { "presentation": "push" } },
    { "patterns": ["/settings"], "properties": { "presentation": "modal" } }
  ]
}
```

#### 7.3 Native-Specific Views
- [ ] Create `app/views/layouts/native.html.erb` (minimal chrome)
- [ ] Detect native context via User-Agent
- [ ] Hide web navigation in native context
- [ ] Adjust safe area insets

**Test:** User-Agent detection works

#### 7.4 Native Bridge JavaScript
- [ ] Create `app/javascript/controllers/native_bridge_controller.js`
- [ ] Handle `window.Turbo.Native` events
- [ ] Implement haptic feedback triggers
- [ ] Handle native share sheet

```javascript
// app/javascript/controllers/native_bridge_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    if (this.isNative) {
      this.configureForNative()
    }
  }

  get isNative() {
    return navigator.userAgent.includes("Turbo Native")
  }

  configureForNative() {
    // Hide web-only elements
    document.querySelectorAll('[data-web-only]').forEach(el => el.remove())
  }

  triggerHaptic(style = "medium") {
    if (this.isNative) {
      window.webkit?.messageHandlers?.haptic?.postMessage({ style })
    }
  }
}
```

**Test:** Native bridge messages sent correctly

#### 7.5 Push Notification Support
- [ ] Create `app/controllers/notifications_controller.rb`
- [ ] Implement device token registration
- [ ] Store tokens in Couchbase
- [ ] Create notification service (future: APNs/FCM)

**Test:** Device tokens save correctly

#### 7.6 Offline Support
- [ ] Enhance service worker (`app/views/pwa/service-worker.js.erb`)
- [ ] Cache static assets aggressively
- [ ] Cache recent API responses
- [ ] Show offline indicator

**Test:** App shows cached data when offline

#### 7.7 iOS/Android Shell Documentation
- [ ] Document Hotwire Native iOS setup
- [ ] Document Hotwire Native Android setup
- [ ] Create app icon assets
- [ ] Document App Store/Play Store requirements

**Test:** Documentation is complete

### Checkpoint 7: Native-Ready
- [ ] Bridge endpoint returns valid config
- [ ] Native detection works
- [ ] Views render correctly in native context
- [ ] Offline mode functional
- [ ] Documentation complete for native app setup

---

## Phase 8: Polish & Deploy

### Objective
Final polish, performance optimization, and production deployment.

### Tasks

#### 8.1 Performance Optimization
- [ ] Add database indexes (Couchbase GSI)
- [ ] Optimize N+1 queries
- [ ] Add fragment caching where beneficial
- [ ] Minimize JavaScript bundle size
- [ ] Optimize images (lazy loading, WebP)

**Test:** Lighthouse score > 90

#### 8.2 Error Monitoring
- [ ] Add error tracking (Sentry or similar)
- [ ] Configure error notifications
- [ ] Add request tracing
- [ ] Set up uptime monitoring

**Test:** Errors report to monitoring service

#### 8.3 Security Hardening
- [ ] Review CSP headers
- [ ] Enable HSTS
- [ ] Audit with Brakeman
- [ ] Review authentication flow
- [ ] Secure credential storage

**Test:** `bundle exec brakeman` passes

#### 8.4 Production Configuration
- [ ] Configure production Couchbase cluster
- [ ] Set up SSL certificates
- [ ] Configure production environment variables
- [ ] Set up backup strategy

**Test:** Production config validates

#### 8.5 Deployment
- [ ] Deploy with Kamal
- [ ] Configure health checks
- [ ] Set up rolling deployments
- [ ] Configure autoscaling (if needed)

**Test:** App runs in production

#### 8.6 Documentation
- [ ] Update README.md
- [ ] Document all environment variables
- [ ] Create user guide
- [ ] Document API endpoints

**Test:** New developer can onboard with docs

### Checkpoint 8: Production Ready
- [ ] App deployed and accessible
- [ ] All monitoring in place
- [ ] Documentation complete
- [ ] Performance acceptable
- [ ] Security audit passed

---

## RSpec Testing Strategy

### Test Pyramid

```
                    /\
                   /  \
                  / E2E\        <- 10% (System tests)
                 /______\
                /        \
               /Integration\    <- 30% (Request specs)
              /____________\
             /              \
            /     Unit       \  <- 60% (Model, Service specs)
           /_________________ \
```

### Test Types by Directory

```
spec/
  models/           # Unit tests for domain models
  services/         # Unit tests for service objects
  adapters/         # Integration tests for API adapters (VCR)
  jobs/             # Unit tests for background jobs
  requests/         # Integration tests for controllers
  channels/         # Unit tests for Action Cable channels
  views/            # View rendering tests
  system/           # E2E browser tests (Capybara)
  support/          # Shared helpers, factories, VCR config
  cassettes/        # VCR recorded API responses
```

### Testing Conventions

#### Model Specs
```ruby
# spec/models/player_spec.rb
RSpec.describe Player do
  describe 'validations' do
    it { is_expected.to validate_presence_of(:name) }
    it { is_expected.to validate_presence_of(:espn_id) }
  end

  describe '#live_stats' do
    context 'when player has active game' do
      it 'returns current game stats'
    end

    context 'when player has no active game' do
      it 'returns nil'
    end
  end
end
```

#### Service Specs
```ruby
# spec/services/cache_service_spec.rb
RSpec.describe CacheService do
  describe '#fetch' do
    it 'returns cached value when present'
    it 'calls block when cache miss'
    it 'respects TTL settings'
  end
end
```

#### Request Specs
```ruby
# spec/requests/games_spec.rb
RSpec.describe 'Games', type: :request do
  describe 'GET /games' do
    it 'returns scoreboard page' do
      get games_path
      expect(response).to have_http_status(:ok)
      expect(response.body).to include('Today\'s Games')
    end
  end

  describe 'GET /games/:id' do
    it 'returns game detail page'
    it 'returns 404 for invalid game'
  end
end
```

#### System Specs
```ruby
# spec/system/live_scores_spec.rb
RSpec.describe 'Live Scores', type: :system do
  it 'updates scores in real-time', js: true do
    visit games_path

    # Simulate score update broadcast
    Turbo::StreamsChannel.broadcast_replace_to(
      'live_scores',
      target: 'game_123',
      partial: 'games/game_card',
      locals: { game: updated_game }
    )

    expect(page).to have_content('100 - 98')
  end
end
```

### VCR Configuration
```ruby
# spec/support/vcr.rb
VCR.configure do |config|
  config.cassette_library_dir = 'spec/cassettes'
  config.hook_into :webmock
  config.configure_rspec_metadata!

  # Filter sensitive data
  config.filter_sensitive_data('<ESPN_SWID>') { ENV['ESPN_SWID'] }
  config.filter_sensitive_data('<ESPN_S2>') { ENV['ESPN_S2'] }

  # Match requests
  config.default_cassette_options = {
    match_requests_on: [:method, :uri, :body]
  }
end
```

---

## Hotwire Native Quick Reference

### Detection
```ruby
# app/controllers/application_controller.rb
def native_app?
  request.user_agent&.include?('Turbo Native')
end
helper_method :native_app?
```

### Layout Selection
```ruby
# app/controllers/application_controller.rb
layout :determine_layout

private

def determine_layout
  native_app? ? 'native' : 'application'
end
```

### Native-Only Actions
```erb
<!-- Show only in web -->
<div data-web-only>
  <nav class="btm-nav">...</nav>
</div>

<!-- Show only in native -->
<% if native_app? %>
  <!-- Native-specific content -->
<% end %>
```

### Path Configuration
```ruby
# app/controllers/bridge_controller.rb
class BridgeController < ApplicationController
  def index
    render json: {
      settings: {
        tabs: tabs_config,
        rules: navigation_rules
      }
    }
  end

  private

  def tabs_config
    [
      { title: 'Home', path: '/', icon: 'house.fill' },
      { title: 'Games', path: '/games', icon: 'sportscourt.fill' },
      { title: 'Team', path: '/teams/me', icon: 'person.fill' },
      { title: 'League', path: '/leagues/me', icon: 'trophy.fill' }
    ]
  end

  def navigation_rules
    [
      { patterns: ['/games/*'], properties: { presentation: 'push' } },
      { patterns: ['/settings'], properties: { presentation: 'modal' } }
    ]
  end
end
```

---

## Definition of Done (Per Task)

Each task is complete when:

1. **Code Complete**
   - Implementation matches requirements
   - No TODO comments left
   - Code follows Ruby/Rails conventions

2. **Tests Pass**
   - Unit tests written and passing
   - Integration tests where applicable
   - No test warnings

3. **Code Quality**
   - RuboCop passes
   - No N+1 queries
   - No security warnings (Brakeman)

4. **Documentation**
   - Public methods documented
   - Complex logic has comments
   - README updated if needed

5. **Review Ready**
   - Changes committed with clear message
   - PR description explains changes
   - Screenshots for UI changes

---

## Additional Wishlist Features (Post-MVP)

These features can be added after the MVP is complete:

### Phase 9: Advanced Features
- [ ] Player comparison tool
- [ ] Trade analyzer
- [ ] Waiver wire recommendations
- [ ] Injury impact analysis
- [ ] Historical stat trends

### Phase 10: Social Features
- [ ] League chat
- [ ] Trash talk notifications
- [ ] Victory celebrations
- [ ] Season recap/awards

### Phase 11: Analytics
- [ ] Personal analytics dashboard
- [ ] Playoff probability calculator
- [ ] Optimal lineup suggestions
- [ ] Rest-of-season projections

### Phase 12: Multi-League
- [ ] Multiple league support
- [ ] Cross-league dashboard
- [ ] League switching

---

## Quick Start Checklist

Ready to start? Here's the order of operations:

1. [ ] Read through this plan completely
2. [ ] Start with Phase 0 (testing setup)
3. [ ] Work through tasks in order
4. [ ] Check off each task as completed
5. [ ] Verify checkpoint before moving to next phase
6. [ ] Commit frequently with descriptive messages
7. [ ] Ask questions when stuck

Let's build something awesome!
