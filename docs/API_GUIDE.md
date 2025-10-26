# Hooparr API Integration Guide

## Overview

Hooparr integrates with two primary data sources:
1. **ESPN Fantasy API** - League, team, roster, transaction data
2. **NBA.com CDN** - Live scores, play-by-play, player stats

Both are unofficial APIs with no official documentation.

---

## ESPN Fantasy API

### Authentication

ESPN requires cookies from an authenticated browser session.

**Required Cookies:**
- `SWID`: Session identifier (format: `{ABC-123-...}`)
- `espn_s2`: Session token (long string)

**How to Get Cookies:**
1. Login to fantasy.espn.com in your browser
2. Open DevTools → Application → Cookies
3. Copy `SWID` and `espn_s2` values
4. Add to `.env` file

**Cookie Lifetime:** ~2 months (re-authenticate when expired)

### Base URL

```ruby
BASE_URL = 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/fba'
```

### API Structure

```
/seasons/{year}/segments/0/leagues/{league_id}?view={view_name}
```

**Path Parameters:**
- `year`: Season year (2024, 2025, etc.)
- `league_id`: Your ESPN league ID (found in URL)

**Query Parameters:**
- `view`: Determines what data is returned

### Common Views

| View | Returns |
|------|---------|
| `mSettings` | League settings, scoring rules |
| `mRoster` | All team rosters |
| `mTeam` | Team info and standings |
| `mMatchup` | Current matchup scores |
| `mTransactions2` | Recent adds, drops, trades |
| `kona_player_info` | Player details |

### Making Requests

```ruby
def make_request(url, view:)
  headers = {
    'Cookie' => "SWID=#{@swid}; espn_s2=#{@espn_s2};"
  }
  
  response = HTTParty.get(
    url,
    query: { view: view },
    headers: headers
  )
  
  JSON.parse(response.body)
end
```

### Rate Limiting

ESPN doesn't publish rate limits, but be conservative:
- **Recommended**: Max 1 request per second
- **Cache aggressively**: 5 minute TTL minimum
- **Batch requests**: Use multiple views in one call when possible

### Example Endpoints

#### Get League Info
```ruby
# GET /seasons/2025/segments/0/leagues/123456?view=mSettings

{
  "id": 123456,
  "settings": {
    "name": "Hoopers League",
    "size": 12,
    "scoringPeriodId": 5  # Current week
  },
  "seasonId": 2025
}
```

#### Get Team Roster
```ruby
# GET /seasons/2025/segments/0/leagues/123456?view=mRoster

{
  "teams": [
    {
      "id": 1,
      "location": "Team",
      "nickname": "Name",
      "abbrev": "TN",
      "roster": {
        "entries": [
          {
            "playerPoolEntry": {
              "player": {
                "id": 3975,
                "fullName": "LeBron James",
                "defaultPositionId": 4,
                "injured": false
              }
            },
            "lineupSlotId": 0  # 0 = PG, 1 = SG, etc.
          }
        ]
      }
    }
  ]
}
```

#### Get Transactions
```ruby
# GET /seasons/2025/segments/0/leagues/123456?view=mTransactions2

{
  "transactions": [
    {
      "id": 123,
      "type": "FREEAGENT",  # ADD, DROP, TRADE, WAIVER
      "teamId": 1,
      "items": [
        {
          "playerId": 3975,
          "type": "ADD",
          "fromTeamId": 0,
          "toTeamId": 1
        }
      ],
      "proposedTime": 1729900800000  # Unix timestamp (ms)
    }
  ]
}
```

#### Get Player Info (Advanced)

Uses custom `X-Fantasy-Filter` header for pagination:

```ruby
filter = {
  "players" => {
    "filterIds" => { "value" => [3975, 2544] },  # Player IDs
    "limit" => 50,
    "offset" => 0
  }
}.to_json

headers = {
  'Cookie' => cookies,
  'X-Fantasy-Filter' => filter
}

# GET /seasons/2025/segments/0/leaguedefaults/3?view=kona_player_info
```

### ESPN Adapter Implementation

```ruby
# app/services/fantasy_data/espn_adapter.rb
module FantasyData
  class EspnAdapter < BaseAdapter
    BASE_URL = 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/fba'

    def initialize
      @swid = ENV['ESPN_SWID']
      @espn_s2 = ENV['ESPN_S2']
    end

    def fetch_league_info(league_id, season: current_season)
      url = "#{BASE_URL}/seasons/#{season}/segments/0/leagues/#{league_id}"
      response = make_request(url, view: 'mSettings')
      normalize_league_info(response)
    end

    def fetch_all_rosters(league_id, season: current_season)
      url = "#{BASE_URL}/seasons/#{season}/segments/0/leagues/#{league_id}"
      response = make_request(url, view: 'mRoster')
      
      response['teams'].map { |team| normalize_roster(team) }
    end

    def fetch_transactions(league_id, season: current_season)
      url = "#{BASE_URL}/seasons/#{season}/segments/0/leagues/#{league_id}"
      response = make_request(url, view: 'mTransactions2')
      
      normalize_transactions(response['transactions'])
    end

    private

    def make_request(url, view:, filter: nil)
      headers = {
        'Cookie' => "SWID=#{@swid}; espn_s2=#{@espn_s2};"
      }
      headers['X-Fantasy-Filter'] = filter if filter

      response = HTTParty.get(url, query: { view: view }, headers: headers)
      
      raise "ESPN API error: #{response.code}" unless response.success?
      
      JSON.parse(response.body)
    rescue => e
      Rails.logger.error("ESPN API request failed: #{e.message}")
      nil
    end

    def normalize_league_info(data)
      {
        league_id: data['id'],
        name: data['settings']['name'],
        season: data['seasonId'],
        current_matchup_period: data['scoringPeriodId'],
        team_count: data['settings']['size']
      }
    end

    def normalize_roster(team)
      {
        team_id: team['id'],
        team_name: "#{team['location']} #{team['nickname']}",
        abbrev: team['abbrev'],
        roster: team['roster']['entries'].map do |entry|
          player = entry['playerPoolEntry']['player']
          {
            player_id: player['id'],
            full_name: player['fullName'],
            position: player['defaultPositionId'],
            injured: player['injured'],
            lineup_slot: entry['lineupSlotId']
          }
        end
      }
    end

    def normalize_transactions(transactions)
      return [] unless transactions

      transactions.map do |txn|
        {
          transaction_id: txn['id'],
          type: txn['type'],
          timestamp: Time.at(txn['proposedTime'] / 1000),
          team_id: txn['teamId'],
          items: txn['items'].map do |item|
            {
              player_id: item['playerId'],
              type: item['type'],
              from_team_id: item['fromTeamId'],
              to_team_id: item['toTeamId']
            }
          end
        }
      end
    end

    def current_season
      Date.today.year
    end
  end
end
```

---

## NBA.com CDN API

### Overview

NBA.com hosts JSON files on a CDN that power their website. These are publicly accessible and require no authentication.

### Base URL

```ruby
BASE_URL = 'https://cdn.nba.com/static/json/liveData'
```

### No Authentication Required

Unlike ESPN, these endpoints are completely public.

### Key Endpoints

#### Today's Scoreboard
```ruby
# GET /scoreboard/todaysScoreboard_00.json

{
  "scoreboard": {
    "gameDate": "2024-10-26",
    "games": [
      {
        "gameId": "0022400123",
        "gameStatus": 2,  # 1=scheduled, 2=live, 3=final
        "period": 3,
        "gameClock": "PT05M23.00S",
        "homeTeam": {
          "teamId": 1610612747,
          "teamName": "Lakers",
          "teamTricode": "LAL",
          "score": 89
        },
        "awayTeam": {
          "teamId": 1610612738,
          "teamName": "Celtics",
          "teamTricode": "BOS",
          "score": 95
        }
      }
    ]
  }
}
```

#### Play-by-Play
```ruby
# GET /playbyplay/playbyplay_{gameId}.json

{
  "game": {
    "gameId": "0022400123",
    "actions": [
      {
        "actionNumber": 1,
        "clock": "PT11M42.00S",
        "period": 1,
        "teamId": 1610612747,
        "personId": 2544,
        "actionType": "2pt",
        "shotResult": "Made",
        "pointsTotal": 2,
        "description": "James 2' Driving Layup (2 PTS)",
        "scoreHome": "2",
        "scoreAway": "0"
      }
    ]
  }
}
```

#### Box Score
```ruby
# GET /boxscore/boxscore_{gameId}.json

{
  "game": {
    "gameId": "0022400123",
    "homeTeam": {
      "teamId": 1610612747,
      "players": [
        {
          "personId": 2544,
          "name": "LeBron James",
          "statistics": {
            "points": 28,
            "reboundsTotal": 8,
            "assists": 7,
            "steals": 2,
            "blocks": 1,
            "turnovers": 3,
            "minutes": "PT35M12.00S"
          }
        }
      ]
    },
    "awayTeam": { ... }
  }
}
```

### Rate Limiting

No official limits, but:
- **Recommended**: Max 2 requests per second
- **Cache everything**: These don't change rapidly
- **Poll during games**: Every 30-60 seconds
- **Don't poll finished games**: Cache final scores permanently

### NBA.com Adapter Implementation

```ruby
# app/services/basketball_data/nba_cdn_adapter.rb
module BasketballData
  class NbaCdnAdapter < BaseAdapter
    BASE_URL = 'https://cdn.nba.com/static/json/liveData'

    def fetch_live_score(game_id)
      url = "#{BASE_URL}/scoreboard/todaysScoreboard_00.json"
      response = HTTParty.get(url)
      
      games = JSON.parse(response.body)['scoreboard']['games']
      game_data = games.find { |g| g['gameId'] == game_id }
      
      normalize_live_score(game_data)
    rescue => e
      Rails.logger.error("NBA CDN fetch_live_score error: #{e.message}")
      nil
    end

    def fetch_play_by_play(game_id)
      url = "#{BASE_URL}/playbyplay/playbyplay_#{game_id}.json"
      response = HTTParty.get(url)
      
      data = JSON.parse(response.body)
      normalize_play_by_play(data['game'])
    rescue => e
      Rails.logger.error("NBA CDN fetch_play_by_play error: #{e.message}")
      nil
    end

    def fetch_player_stats(game_id, player_id)
      url = "#{BASE_URL}/boxscore/boxscore_#{game_id}.json"
      response = HTTParty.get(url)
      
      data = JSON.parse(response.body)
      normalize_player_stats(data['game'], player_id)
    rescue => e
      Rails.logger.error("NBA CDN fetch_player_stats error: #{e.message}")
      nil
    end

    def fetch_todays_games
      url = "#{BASE_URL}/scoreboard/todaysScoreboard_00.json"
      response = HTTParty.get(url)
      
      data = JSON.parse(response.body)
      normalize_games_list(data['scoreboard']['games'])
    rescue => e
      Rails.logger.error("NBA CDN fetch_todays_games error: #{e.message}")
      []
    end

    private

    def normalize_live_score(game_data)
      return nil unless game_data

      {
        game_id: game_data['gameId'],
        status: game_status(game_data['gameStatus']),
        period: game_data['period'],
        clock: parse_clock(game_data['gameClock']),
        home_team: {
          id: game_data['homeTeam']['teamId'],
          name: game_data['homeTeam']['teamName'],
          code: game_data['homeTeam']['teamTricode'],
          score: game_data['homeTeam']['score']
        },
        away_team: {
          id: game_data['awayTeam']['teamId'],
          name: game_data['awayTeam']['teamName'],
          code: game_data['awayTeam']['teamTricode'],
          score: game_data['awayTeam']['score']
        }
      }
    end

    def normalize_play_by_play(game_data)
      return [] unless game_data && game_data['actions']

      game_data['actions'].map do |action|
        {
          action_number: action['actionNumber'],
          clock: parse_clock(action['clock']),
          period: action['period'],
          team_id: action['teamId'],
          player_id: action['personId'],
          action_type: action['actionType'],
          description: action['description'],
          score_home: action['scoreHome'],
          score_away: action['scoreAway']
        }
      end
    end

    def normalize_player_stats(game_data, player_id)
      # Search both home and away teams
      player = find_player_in_boxscore(game_data, player_id)
      return nil unless player

      stats = player['statistics']
      {
        player_id: player['personId'],
        name: player['name'],
        points: stats['points'],
        rebounds: stats['reboundsTotal'],
        assists: stats['assists'],
        steals: stats['steals'],
        blocks: stats['blocks'],
        turnovers: stats['turnovers'],
        minutes: parse_minutes(stats['minutes'])
      }
    end

    def normalize_games_list(games)
      games.map do |game|
        {
          game_id: game['gameId'],
          status: game_status(game['gameStatus']),
          home_team: game['homeTeam']['teamTricode'],
          away_team: game['awayTeam']['teamTricode'],
          start_time: game['gameTimeUTC']
        }
      end
    end

    def find_player_in_boxscore(game_data, player_id)
      [game_data['homeTeam'], game_data['awayTeam']].each do |team|
        player = team['players'].find { |p| p['personId'].to_s == player_id.to_s }
        return player if player
      end
      nil
    end

    def game_status(status_code)
      case status_code
      when 1 then 'scheduled'
      when 2 then 'live'
      when 3 then 'final'
      else 'unknown'
      end
    end

    def parse_clock(clock_string)
      # Convert "PT05M23.00S" to "5:23"
      return '' if clock_string.blank?
      
      match = clock_string.match(/PT(\d+)M(\d+)/)
      return '' unless match
      
      "#{match[1].to_i}:#{match[2].rjust(2, '0')}"
    end

    def parse_minutes(minutes_string)
      # Convert "PT35M12.00S" to 35.2
      return 0 if minutes_string.blank?
      
      match = minutes_string.match(/PT(\d+)M/)
      return 0 unless match
      
      match[1].to_i
    end
  end
end
```

---

## Mapping ESPN Players to NBA Games

### The Challenge

ESPN uses their own player IDs, NBA.com uses different IDs. You need to map between them.

### Solution: Create Mapping Table

```ruby
# app/models/player_mapping.rb
class PlayerMapping
  # Store in Couchbase
  def self.espn_to_nba(espn_player_id)
    doc = CouchbaseService.get("player_map::#{espn_player_id}")
    doc ? doc['nba_player_id'] : nil
  end

  def self.create_mapping(espn_id, nba_id, name)
    CouchbaseService.upsert("player_map::#{espn_id}", {
      espn_player_id: espn_id,
      nba_player_id: nba_id,
      player_name: name,
      type: 'player_mapping'
    })
  end
end
```

### Build Mapping from Names

```ruby
# Initial mapping strategy: match by name
def find_nba_player_id(espn_player_name)
  # Normalize name
  normalized = espn_player_name.downcase.gsub(/[^a-z ]/, '')
  
  # Query NBA roster data
  # (You'll need to fetch full NBA rosters once)
  nba_player = NbaRoster.find_by_normalized_name(normalized)
  nba_player&.id
end
```

---

## Alternative APIs (Future)

### Sportradar (Paid, Official)

**Pros:**
- Official NBA data partner
- True real-time (< 5 second delay)
- Guaranteed uptime
- Push notifications via webhooks

**Cons:**
- Expensive ($$$)
- Requires approval
- Overkill for 13 users

**Pricing:** Trial available, then ~$500+/month

**Use when:** You have 1000+ users and need reliability

### BallDontLie (Free Alternative)

**Pros:**
- Free forever
- No authentication
- Good for basic stats

**Cons:**
- No live play-by-play
- Historical data only
- Rate limited (60 req/min)

**Use when:** You want season averages, not live scores

---

## Error Handling Best Practices

```ruby
def fetch_with_retry(max_attempts: 3)
  attempts = 0
  
  begin
    attempts += 1
    yield
  rescue HTTParty::Error, JSON::ParserError => e
    if attempts < max_attempts
      sleep(2 ** attempts)  # Exponential backoff
      retry
    else
      Rails.logger.error("Max retries reached: #{e.message}")
      nil
    end
  end
end

# Usage
fetch_with_retry do
  HTTParty.get(url)
end
```

---

## Testing with VCR

Record API responses for tests:

```ruby
# spec/spec_helper.rb
require 'vcr'

VCR.configure do |c|
  c.cassette_library_dir = 'spec/vcr_cassettes'
  c.hook_into :webmock
  c.filter_sensitive_data('<ESPN_S2>') { ENV['ESPN_S2'] }
  c.filter_sensitive_data('<ESPN_SWID>') { ENV['ESPN_SWID'] }
end

# spec/services/espn_adapter_spec.rb
RSpec.describe FantasyData::EspnAdapter do
  it 'fetches league info' do
    VCR.use_cassette('espn_league_info') do
      result = subject.fetch_league_info(123456)
      expect(result[:name]).to eq('Hoopers League')
    end
  end
end
```

---

## API Reference Quick Links

**ESPN Fantasy:**
- Community docs: https://github.com/cwendt94/espn-api
- Python client: https://github.com/cwendt94/espn-api (good for understanding endpoints)

**NBA.com:**
- Unofficial docs: https://github.com/swar/nba_api
- CDN explorer: Check browser Network tab on nba.com

**Rate Limit Monitoring:**
```ruby
# Track API calls
Rails.cache.increment("api_calls:espn:#{Date.today}")
Rails.cache.increment("api_calls:nba:#{Date.today}")

# Check in console
Rails.cache.read("api_calls:espn:#{Date.today}")
# => 247 (total calls today)
```

---

## Complete Example: Fetching Live Scores

```ruby
# app/services/live_game_service.rb
class LiveGameService
  def initialize(provider: nil)
    @provider = BasketballData::ProviderFactory.build(provider)
  end

  # Get current score with caching
  def current_score(game_id)
    cache_key = "live_score:#{game_id}"
    
    Rails.cache.fetch(cache_key, expires_in: 30.seconds) do
      score = @provider.fetch_live_score(game_id)
      
      # Track API call
      Rails.cache.increment("api_calls:nba:#{Date.today}")
      
      score
    end
  rescue => e
    # Graceful degradation: return stale cache
    Rails.logger.error("Live score fetch failed: #{e.message}")
    Rails.cache.read(cache_key) || default_score(game_id)
  end

  # Get all today's games
  def todays_games(filter: nil)
    games = Rails.cache.fetch("todays_games", expires_in: 5.minutes) do
      @provider.fetch_todays_games
    end

    # Filter by team if needed
    if filter
      games.select { |g| g[:home_team] == filter || g[:away_team] == filter }
    else
      games
    end
  end

  # Get games with my players
  def games_with_my_players(league_id, team_id)
    # Get my roster
    roster_service = FantasyLeagueService.new(league_id)
    my_roster = roster_service.my_roster(team_id)
    
    # Get today's games
    all_games = todays_games
    
    # Filter games where I have players
    all_games.select do |game|
      has_player_in_game?(my_roster, game)
    end
  end

  private

  def default_score(game_id)
    {
      game_id: game_id,
      status: 'unavailable',
      error: true,
      home_team: { score: 0 },
      away_team: { score: 0 }
    }
  end

  def has_player_in_game?(roster, game)
    # Check if any roster player's team matches game teams
    roster[:roster].any? do |player|
      team_code = player[:pro_team_code]
      team_code == game[:home_team] || team_code == game[:away_team]
    end
  end
end
```

---

## Complete Example: Syncing League Data

```ruby
# app/jobs/sync_league_data_job.rb
class SyncLeagueDataJob < ApplicationJob
  queue_as :default

  def perform(league_id)
    fantasy_service = FantasyLeagueService.new(league_id)
    
    # Fetch fresh data from ESPN
    league_info = fantasy_service.league_info(skip_cache: true)
    rosters = fantasy_service.all_rosters(skip_cache: true)
    transactions = fantasy_service.recent_transactions(limit: 50, skip_cache: true)
    
    # Save to Couchbase
    save_league(league_info)
    rosters.each { |roster| save_roster(league_id, roster) }
    transactions.each { |txn| save_transaction(league_id, txn) }
    
    # Invalidate caches
    Rails.cache.delete("league_info:#{league_id}")
    Rails.cache.delete("all_rosters:#{league_id}")
    
    Rails.logger.info("✓ Synced league #{league_id}: #{rosters.count} teams, #{transactions.count} transactions")
  end

  private

  def save_league(league_info)
    League.new(league_info).save
  end

  def save_roster(league_id, roster)
    Team.new(roster.merge(league_id: league_id)).save
  end

  def save_transaction(league_id, transaction)
    Transaction.new(transaction.merge(league_id: league_id)).save
  end
end
```

---

## API Response Times

**Typical response times:**

| Endpoint | Average | Cache Hit |
|----------|---------|-----------|
| ESPN League Info | 200-400ms | < 5ms |
| ESPN Rosters | 300-600ms | < 5ms |
| ESPN Transactions | 200-400ms | < 5ms |
| NBA.com Scoreboard | 100-300ms | < 5ms |
| NBA.com Play-by-Play | 150-400ms | < 5ms |
| NBA.com Box Score | 200-500ms | < 5ms |

**Why caching matters:**
- Without cache: 300ms per request
- With cache (hit): < 5ms per request
- **60x faster with caching!**

---

## Debugging API Issues

### Enable Debug Logging

```ruby
# In adapter
def make_request(url, **options)
  Rails.logger.debug("API Request: #{url}")
  Rails.logger.debug("Options: #{options.inspect}")
  
  response = HTTParty.get(url, options)
  
  Rails.logger.debug("Response Code: #{response.code}")
  Rails.logger.debug("Response Body: #{response.body[0..500]}...")
  
  response
end
```

### Test in Rails Console

```ruby
# Test ESPN adapter
adapter = FantasyData::EspnAdapter.new
result = adapter.fetch_league_info(YOUR_LEAGUE_ID)
puts JSON.pretty_generate(result)

# Test NBA adapter
adapter = BasketballData::NbaCdnAdapter.new
games = adapter.fetch_todays_games
puts games.inspect

# Test with specific game
score = adapter.fetch_live_score("0022400123")
puts score.inspect
```

### Check API Responses Manually

```bash
# Test ESPN API (replace with your cookies and league ID)
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/fba/seasons/2025/segments/0/leagues/YOUR_LEAGUE_ID?view=mSettings' \
  -H 'Cookie: SWID={YOUR-SWID}; espn_s2=YOUR-ESPN-S2'

# Test NBA.com API (no auth needed)
curl 'https://cdn.nba.com/static/json/liveData/scoreboard/todaysScoreboard_00.json'
```

---

## API Data Structures Reference

### ESPN Position IDs

```ruby
ESPN_POSITIONS = {
  0 => 'PG',   # Point Guard
  1 => 'SG',   # Shooting Guard
  2 => 'SF',   # Small Forward
  3 => 'PF',   # Power Forward
  4 => 'C',    # Center
  5 => 'G',    # Guard (either)
  6 => 'F',    # Forward (either)
  7 => 'UTIL', # Utility
  12 => 'BE'   # Bench
}
```

### ESPN Transaction Types

```ruby
ESPN_TRANSACTION_TYPES = {
  'FREEAGENT' => 'Free Agent Add',
  'WAIVER' => 'Waiver Claim',
  'TRADE_ACCEPT' => 'Trade',
  'LINEUP' => 'Lineup Change',
  'DRAFT' => 'Draft Pick'
}
```

### NBA Game Status Codes

```ruby
NBA_GAME_STATUS = {
  1 => 'scheduled',  # Game hasn't started
  2 => 'live',       # Game in progress
  3 => 'final'       # Game finished
}
```

### NBA Team ID to Tricode Mapping

```ruby
NBA_TEAMS = {
  1610612738 => 'BOS', # Boston Celtics
  1610612751 => 'BKN', # Brooklyn Nets
  1610612752 => 'NYK', # New York Knicks
  1610612755 => 'PHI', # Philadelphia 76ers
  1610612761 => 'TOR', # Toronto Raptors
  1610612741 => 'CHI', # Chicago Bulls
  1610612739 => 'CLE', # Cleveland Cavaliers
  1610612765 => 'DET', # Detroit Pistons
  1610612754 => 'IND', # Indiana Pacers
  1610612749 => 'MIL', # Milwaukee Bucks
  1610612737 => 'ATL', # Atlanta Hawks
  1610612766 => 'CHA', # Charlotte Hornets
  1610612748 => 'MIA', # Miami Heat
  1610612753 => 'ORL', # Orlando Magic
  1610612764 => 'WAS', # Washington Wizards
  1610612743 => 'DEN', # Denver Nuggets
  1610612750 => 'MIN', # Minnesota Timberwolves
  1610612760 => 'OKC', # Oklahoma City Thunder
  1610612757 => 'POR', # Portland Trail Blazers
  1610612762 => 'UTA', # Utah Jazz
  1610612744 => 'GSW', # Golden State Warriors
  1610612746 => 'LAC', # LA Clippers
  1610612747 => 'LAL', # Los Angeles Lakers
  1610612756 => 'PHX', # Phoenix Suns
  1610612758 => 'SAC', # Sacramento Kings
  1610612742 => 'DAL', # Dallas Mavericks
  1610612745 => 'HOU', # Houston Rockets
  1610612763 => 'MEM', # Memphis Grizzlies
  1610612740 => 'NOP', # New Orleans Pelicans
  1610612759 => 'SAS'  # San Antonio Spurs
}
```

---

## Webhook Support (Future)

Neither ESPN nor NBA.com offer webhooks, but you can simulate them:

```ruby
# app/jobs/poll_and_broadcast_job.rb
class PollAndBroadcastJob < ApplicationJob
  queue_as :default

  def perform
    # Poll for changes
    old_scores = Game.current_scores
    new_scores = fetch_latest_scores
    
    # Detect changes
    changes = detect_changes(old_scores, new_scores)
    
    # Broadcast to connected clients
    changes.each do |change|
      broadcast_change(change)
    end
  end

  private

  def broadcast_change(change)
    Turbo::StreamsChannel.broadcast_update_to(
      "game_#{change[:game_id]}",
      target: "score",
      partial: "games/score",
      locals: { game: change }
    )
  end
end
```

---

## API Best Practices Summary

✅ **Always cache** - Use appropriate TTLs  
✅ **Handle errors gracefully** - Return stale cache on failure  
✅ **Respect rate limits** - Don't hammer APIs  
✅ **Normalize responses** - Standard format across adapters  
✅ **Log everything** - Debug issues quickly  
✅ **Test with VCR** - Record real API responses  
✅ **Monitor API usage** - Track calls per day  
✅ **Use exponential backoff** - Retry with delays  

❌ **Don't store raw API responses** - Normalize first  
❌ **Don't hit APIs on every page load** - Use cache  
❌ **Don't ignore error responses** - Handle them  
❌ **Don't commit API keys** - Use ENV vars  

---

## Next Steps

1. **Implement adapters** - Start with NBA.com (easier, no auth)
2. **Test in console** - Verify responses work
3. **Add caching** - Wrap in `Rails.cache.fetch`
4. **Build service layer** - Create `LiveGameService`
5. **Setup background jobs** - Poll every 30-60 seconds
6. **Add Turbo Streams** - Push updates to clients

For implementation details, see:
- **ARCHITECTURE.md** - Adapter pattern structure
- **SETUP.md** - Configuration steps
- **CLAUDE.md** - Project overview

---

## Troubleshooting Guide

**Problem:** ESPN returns 401 Unauthorized  
**Solution:** Cookies expired, get new ones (see SETUP.md Step 7)

**Problem:** NBA.com returns 404  
**Solution:** Game ID format wrong, should be 10 digits (e.g., "0022400123")

**Problem:** Slow API responses  
**Solution:** Add/check caching, verify TTLs are set

**Problem:** Stale data showing  
**Solution:** Clear cache: `Rails.cache.clear` or lower TTLs

**Problem:** Rate limit errors  
**Solution:** Increase delays between requests, cache more aggressively

**Problem:** Player stats not matching  
**Solution:** Check ESPN to NBA player ID mapping, may need manual mapping

---

## Resources

- **ESPN API Community Docs**: https://github.com/cwendt94/espn-api
- **NBA.com API Exploration**: https://github.com/swar/nba_api  
- **HTTParty Docs**: https://github.com/jnunemaker/httparty
- **VCR Testing**: https://github.com/vcr/vcr
- **Couchbase Ruby SDK**: https://docs.couchbase.com/ruby-sdk/current/hello-world/start-using-sdk.html
