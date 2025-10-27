# Hooparr Setup Guide

## Prerequisites

- **Ruby**: 3.2+ 
- **Rails**: 7.1+
- **Node.js**: 18+
- **Couchbase**: Server 7.6+ or Capella account
- **Git**: Latest version

---

## Quick Start (5 Minutes)

```bash
# Clone and setup
git clone <your-repo>
cd hooparr
bundle install
npm install

# Copy environment file
cp .env.example .env

# Start Rails server
rails server

# Visit http://localhost:3000
```

---

## Detailed Setup

### Step 1: Create New Rails App

```bash
# Create app with Tailwind CSS
rails new hooparr --css=tailwind
cd hooparr

# Initialize git
git init
git add .
git commit -m "Initial Rails setup"
```

### Step 2: Install Dependencies

**Add to Gemfile:**
```ruby
# Gemfile
gem 'couchbase'        # Couchbase SDK
gem 'httparty'         # HTTP requests
gem 'turbo-rails'      # Already included
gem 'stimulus-rails'   # Already included

# Development/Test
group :development, :test do
  gem 'dotenv-rails'   # Environment variables
  gem 'pry-rails'      # Better console
end
```

**Install gems:**
```bash
bundle install
```

**Install Node packages:**
```bash
npm install -D daisyui@latest
```

### Step 3: Configure Tailwind + daisyUI

**Update `tailwind.config.js`:**
```javascript
module.exports = {
  content: [
    './app/views/**/*.html.erb',
    './app/helpers/**/*.rb',
    './app/assets/stylesheets/**/*.css',
    './app/javascript/**/*.js'
  ],
  theme: {
    extend: {},
  },
  plugins: [require("daisyui")],
  
  daisyui: {
    themes: [
      {
        hooparr: {
          "primary": "#1e40af",      // Blue
          "secondary": "#7c3aed",    // Purple
          "accent": "#f59e0b",       // Amber
          "neutral": "#1f2937",      // Dark gray
          "base-100": "#ffffff",     // White
          "info": "#3b82f6",
          "success": "#10b981",
          "warning": "#f59e0b",
          "error": "#ef4444",
        },
      },
      "dark",
      "light",
    ],
  },
}
```

**Update application layout:**
```erb
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html data-theme="hooparr">
<head>
  <title>Hooparr - Fantasy Basketball</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="mobile-web-app-capable" content="yes">
  <%= csrf_meta_tags %>
  <%= csp_meta_tag %>
  <%= stylesheet_link_tag "tailwind", "inter-font", "data-turbo-track": "reload" %>
  <%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>
  <%= javascript_importmap_tags %>
</head>

<body class="bg-base-100">
  <%= yield %>
</body>
</html>
```

### Step 4: Setup Couchbase

**Option A: Couchbase Capella (Cloud - Recommended)**

1. **Sign up**: https://cloud.couchbase.com/sign-up
2. **Create free tier cluster**:
   - Name: `hooparr-dev`
   - Provider: AWS, Azure, or GCP
   - Region: Closest to you
3. **Create buckets**:
   - `hooparr` (main data)
   - `hooparr_cache` (Rails cache)
4. **Create database access credentials**:
   - Username: `hooparr_admin`
   - Password: (generate secure password)
5. **Get connection string**: Copy from "Connect" tab

**Option B: Local Couchbase (Development)**

```bash
# Using Docker (easiest)
docker run -d \
  --name couchbase \
  -p 8091-8096:8091-8096 \
  -p 11210-11211:11210-11211 \
  couchbase:enterprise-7.6.0

# Wait 30 seconds, then setup via Web UI
open http://localhost:8091

# Setup wizard:
# 1. Cluster name: hooparr-local
# 2. Admin username: Administrator
# 3. Admin password: password (dev only!)
# 4. Accept defaults for rest

# Create buckets via UI or CLI:
docker exec -it couchbase \
  couchbase-cli bucket-create \
  -c localhost:8091 \
  -u Administrator \
  -p password \
  --bucket hooparr \
  --bucket-type couchbase \
  --bucket-ramsize 512

docker exec -it couchbase \
  couchbase-cli bucket-create \
  -c localhost:8091 \
  -u Administrator \
  -p password \
  --bucket hooparr_cache \
  --bucket-type couchbase \
  --bucket-ramsize 256
```

**Create indexes (both options):**
```bash
# Access Query Workbench: http://localhost:8091 or Capella UI
# Run these N1QL queries:

CREATE PRIMARY INDEX ON `hooparr`;
CREATE PRIMARY INDEX ON `hooparr_cache`;

CREATE INDEX idx_type ON `hooparr`(type);
CREATE INDEX idx_league_teams ON `hooparr`(league_id) WHERE type = 'team';
CREATE INDEX idx_team_players ON `hooparr`(team_id) WHERE type = 'player';
```

### Step 5: Configure Couchbase in Rails

**Create initializer:**
```ruby
# config/initializers/couchbase.rb
require 'couchbase'

COUCHBASE_CLUSTER = Couchbase::Cluster.connect(
  ENV.fetch("COUCHBASE_CONNECTION_STRING", "couchbase://localhost"),
  username: ENV.fetch("COUCHBASE_USERNAME", "Administrator"),
  password: ENV.fetch("COUCHBASE_PASSWORD", "password")
)

COUCHBASE_BUCKET = COUCHBASE_CLUSTER.bucket(
  ENV.fetch("COUCHBASE_BUCKET", "hooparr")
)

COUCHBASE_COLLECTION = COUCHBASE_BUCKET.default_collection

Rails.logger.info "✓ Couchbase connected: #{ENV['COUCHBASE_BUCKET']}"
```

**Configure Rails cache store:**
```ruby
# config/application.rb
module Hooparr
  class Application < Rails::Application
    # ... existing config

    # Rails 8 uses Solid Cache by default (SQLite-backed)
    # For production or if you need faster caching, use Couchbase's built-in memory cache:
    # config.cache_store = :couchbase_store, {
    #   connection_string: ENV.fetch("COUCHBASE_CONNECTION_STRING", "couchbase://localhost"),
    #   username: ENV.fetch("COUCHBASE_USERNAME", "Administrator"),
    #   password: ENV.fetch("COUCHBASE_PASSWORD", "password"),
    #   bucket: ENV.fetch("COUCHBASE_CACHE_BUCKET", "hooparr_cache")
    # }

    # Background jobs - Rails 8 uses Solid Queue by default
    config.active_job.queue_adapter = :solid_queue
  end
end
```

### Step 6: Environment Variables

**Create `.env` file:**
```bash
# .env (DO NOT COMMIT)

# Basketball Data Provider
BASKETBALL_DATA_PROVIDER=nba_cdn

# Fantasy Data Provider  
FANTASY_DATA_PROVIDER=espn

# ESPN Authentication (get from browser cookies after login)
ESPN_SWID=your_swid_cookie_here
ESPN_S2=your_espn_s2_cookie_here

# Couchbase Configuration
COUCHBASE_CONNECTION_STRING=couchbase://localhost
COUCHBASE_USERNAME=Administrator
COUCHBASE_PASSWORD=password
COUCHBASE_BUCKET=hooparr
COUCHBASE_CACHE_BUCKET=hooparr_cache

# Rails
RAILS_ENV=development

# Note: Rails 8 uses Solid Queue (no Redis needed for development)
# Solid Queue uses SQLite by default for job queue storage
```

**Create `.env.example` (commit this):**
```bash
# .env.example

BASKETBALL_DATA_PROVIDER=nba_cdn
FANTASY_DATA_PROVIDER=espn

ESPN_SWID=
ESPN_S2=

COUCHBASE_CONNECTION_STRING=couchbase://localhost
COUCHBASE_USERNAME=Administrator
COUCHBASE_PASSWORD=password
COUCHBASE_BUCKET=hooparr
COUCHBASE_CACHE_BUCKET=hooparr_cache
```

**Add to `.gitignore`:**
```bash
# .gitignore
.env
.env.local
```

### Step 7: Getting ESPN Cookies

ESPN Fantasy API requires authentication cookies from your browser.

**Chrome/Safari/Firefox:**

1. **Login** to ESPN Fantasy Basketball in your browser
2. **Open Developer Tools**:
   - Chrome/Edge: F12 or Cmd+Option+I (Mac)
   - Safari: Cmd+Option+I (enable in Preferences > Advanced)
   - Firefox: F12
3. **Go to Application/Storage tab** → Cookies → `https://fantasy.espn.com`
4. **Find these cookies**:
   - `SWID`: Copy the value (looks like `{ABC123...}`)
   - `espn_s2`: Copy the value (long string)
5. **Add to `.env`**:
   ```bash
   ESPN_SWID={YOUR-SWID-VALUE}
   ESPN_S2=YOUR-ESPN-S2-VALUE
   ```

**Notes:**
- Cookies expire after ~2 months
- Don't share these cookies (they're your authentication)
- Re-do this process when cookies expire

### Step 8: Create Directory Structure

```bash
# Service directories
mkdir -p app/services/basketball_data
mkdir -p app/services/fantasy_data

# Create base files
touch app/services/basketball_data/base_adapter.rb
touch app/services/basketball_data/nba_cdn_adapter.rb
touch app/services/basketball_data/provider_factory.rb
touch app/services/fantasy_data/base_adapter.rb
touch app/services/fantasy_data/espn_adapter.rb
touch app/services/couchbase_service.rb
touch app/services/live_game_service.rb
touch app/services/fantasy_league_service.rb

# Jobs
rails generate job UpdateLiveScores
rails generate job SyncLeagueData
rails generate job FetchDailySchedule

# Controllers
rails generate controller Home index
rails generate controller Games index show
rails generate controller Teams show
rails generate controller Leagues show
rails generate controller Transactions index

# Models (plain Ruby, no migrations needed)
mkdir -p app/models
touch app/models/league.rb
touch app/models/team.rb
touch app/models/player.rb
touch app/models/game.rb
```

### Step 9: Configure Routes

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root 'home#index'
  
  resources :games, only: [:index, :show] do
    member do
      get :plays  # Play-by-play
    end
  end
  
  resources :teams, only: [:show] do
    member do
      get :matchup
    end
  end
  
  resources :leagues, only: [:show] do
    member do
      get :standings
    end
  end
  
  resources :transactions, only: [:index]
  
  # Health check
  get '/health', to: proc { [200, {}, ['OK']] }
end
```

### Step 10: Solid Queue Configuration (Rails 8 Background Jobs)

Rails 8 includes Solid Queue by default - no Redis required! Solid Queue uses your database (SQLite in development) to store background jobs.

**Already configured by default:**
- Job queue storage: SQLite (development) or your production DB
- Queue adapter: `solid_queue` (set in config/application.rb)
- Web UI available via Mission Control Jobs (optional)

**Optional: Install Mission Control for job monitoring:**
```bash
bundle add mission_control-jobs
```

Then visit `http://localhost:3000/jobs` to see your background jobs dashboard.

**Note:** Solid Queue runs automatically with `bin/dev` - no separate process needed!

### Step 11: Start Development Environment

**Option 1: Use bin/dev (Recommended - starts everything):**
```bash
./bin/dev
```

This starts:
- Rails server
- Solid Queue worker (background jobs)
- Tailwind CSS watcher

**Option 2: Manual start (separate terminals):**

**Terminal 1 - Rails server:**
```bash
rails server
```

**Terminal 2 - Solid Queue:**
```bash
bin/jobs
```

**Terminal 3 - Tailwind watcher:**
```bash
rails tailwindcss:watch
```

**Visit app:**
```
http://localhost:3000
```

---

## Verification Checklist

After setup, verify everything works:

```bash
# Test Rails
curl http://localhost:3000/health
# Should return: OK

# Test Couchbase connection
rails console
> COUCHBASE_COLLECTION.upsert("test", { hello: "world" })
> COUCHBASE_COLLECTION.get("test")
# Should return document

# Test cache
rails console
> Rails.cache.write("test", "value")
> Rails.cache.read("test")
# Should return: "value"

# Test Solid Queue (background jobs)
rails console
> UpdateLiveScoresJob.perform_later
# Check rails server logs or bin/jobs output for execution
```

---

## Common Issues & Solutions

### Issue: Couchbase connection fails

**Error:** `Couchbase::Error::Timeout` or `Connection refused`

**Solutions:**
```bash
# 1. Check Couchbase is running
docker ps | grep couchbase

# 2. Verify connection string
echo $COUCHBASE_CONNECTION_STRING

# 3. Test connection manually
curl http://localhost:8091

# 4. Check credentials
# Visit http://localhost:8091 and login with your username/password

# 5. Restart Couchbase
docker restart couchbase
```

### Issue: ESPN cookies not working

**Error:** `401 Unauthorized` from ESPN API

**Solutions:**
```bash
# 1. Cookies expired - get new ones (see Step 7)

# 2. Check cookie format in .env
# SWID should include curly braces: {ABC-123...}
# espn_s2 should be a long string with no spaces

# 3. Verify you're logged into ESPN Fantasy Basketball
# Not just ESPN.com - must be fantasy.espn.com

# 4. Check if league is private
# Private leagues require valid cookies
# Public leagues work without cookies
```

### Issue: daisyUI classes not working

**Error:** Styles not applying

**Solutions:**
```bash
# 1. Verify daisyUI is in package.json
cat package.json | grep daisyui

# 2. Check tailwind.config.js has plugin
cat tailwind.config.js | grep daisyui

# 3. Restart Rails server
# Tailwind needs restart after config changes

# 4. Force rebuild Tailwind
rails tailwindcss:build

# 5. Clear browser cache
# Cmd+Shift+R (Mac) or Ctrl+F5 (Windows)
```

### Issue: Background jobs not running

**Error:** Scores not updating

**Solutions:**
```bash
# 1. Check Solid Queue is running
ps aux | grep solid_queue
# Should see bin/jobs process if running manually

# 2. Check job queue
rails console
> SolidQueue::Job.count
# Should show number of jobs

# 3. Check Rails logs
tail -f log/development.log
# Look for job execution messages

# 4. Restart Solid Queue
# If using bin/dev, restart the whole process
# If manual: pkill -f bin/jobs && bin/jobs

# 5. Check database connection
rails console
> ActiveRecord::Base.connection.active?
# Should return: true
```

### Issue: Turbo not updating live scores

**Error:** Page not refreshing automatically

**Solutions:**
```erb
# 1. Verify turbo_stream_from in view
<%= turbo_stream_from "game_#{@game.id}" %>

# 2. Check Action Cable connection in browser console
# Should see: "WebSocket connected"

# 3. Verify broadcast target matches
<!-- View -->
<div id="game_123_score">

<!-- Job -->
target: "game_123_score"  # Must match exactly

# 4. Check Rails logs for broadcasts
tail -f log/development.log | grep "Turbo::StreamsChannel"
```

---

## Development Workflow

### Daily Startup

```bash
# Rails 8 includes bin/dev by default!
# It uses Procfile.dev to start all services

# Optional: Customize bin/dev to start Couchbase
# Edit the existing bin/dev file and add:

# Start Couchbase (if using Docker)
docker start couchbase 2>/dev/null || true

# Then the original bin/dev content runs Rails + Solid Queue + Tailwind
```

**Then just run:**
```bash
./bin/dev
```

The default `Procfile.dev` already includes:
- Web server (Rails)
- Jobs (Solid Queue)
- CSS (Tailwind watcher)

### Testing Changes

```bash
# Run tests
rspec

# Run specific test
rspec spec/services/live_game_service_spec.rb

# Check code style
rubocop

# Run console
rails console
```

### Database Management

```bash
# Backup Couchbase bucket
curl -X POST http://localhost:8091/controller/createReplication \
  -u Administrator:password \
  -d fromBucket=hooparr \
  -d toCluster=backup \
  -d toBucket=hooparr_backup

# Clear cache bucket (development only)
rails console
> Rails.cache.clear

# View all documents
# Open http://localhost:8091 → Documents → hooparr bucket

# Query via N1QL
rails console
> cluster = COUCHBASE_CLUSTER
> cluster.query("SELECT * FROM `hooparr` WHERE type = 'league' LIMIT 10")
```

---

## Production Setup

### Prerequisites

- Domain name
- Hosting (Render, Heroku, Fly.io, or VPS)
- Couchbase Capella account (free tier)
- Production database for Solid Queue (PostgreSQL or MySQL recommended)

### Step 1: Setup Couchbase Capella

1. **Create production cluster** on Capella
2. **Configure security**:
   - Set IP allowlist (your server IPs)
   - Or use VPC peering
3. **Create buckets**: `hooparr` + `hooparr_cache`
4. **Get connection string**: Save for deployment

### Step 2: Deploy to Render (Example)

**Create `render.yaml`:**
```yaml
services:
  - type: web
    name: hooparr
    env: ruby
    buildCommand: bundle install && rails assets:precompile
    startCommand: bundle exec rails server -p $PORT -e production
    envVars:
      - key: RAILS_ENV
        value: production
      - key: RAILS_MASTER_KEY
        sync: false
      - key: COUCHBASE_CONNECTION_STRING
        sync: false
      - key: COUCHBASE_USERNAME
        sync: false
      - key: COUCHBASE_PASSWORD
        sync: false
      - key: ESPN_SWID
        sync: false
      - key: ESPN_S2
        sync: false
        
  - type: worker
    name: hooparr-jobs
    env: ruby
    buildCommand: bundle install
    startCommand: bin/jobs
    envVars:
      - key: RAILS_ENV
        value: production
```

**Deploy:**
```bash
git push render main
```

### Step 3: Environment Variables (Production)

Set these in your hosting dashboard:

```bash
RAILS_ENV=production
RAILS_MASTER_KEY=<your-master-key>

BASKETBALL_DATA_PROVIDER=nba_cdn
FANTASY_DATA_PROVIDER=espn

ESPN_SWID=<your-swid>
ESPN_S2=<your-s2>

COUCHBASE_CONNECTION_STRING=<capella-connection-string>
COUCHBASE_USERNAME=<capella-username>
COUCHBASE_PASSWORD=<capella-password>
COUCHBASE_BUCKET=hooparr
COUCHBASE_CACHE_BUCKET=hooparr_cache

# Optional: Use Couchbase for caching instead of Solid Cache
# See Step 5 in config/application.rb for configuration
```

### Step 4: SSL/HTTPS

```ruby
# config/environments/production.rb
Rails.application.configure do
  # Force SSL
  config.force_ssl = true
  
  # Use secure cookies
  config.session_store :cookie_store, 
    key: '_hooparr_session',
    secure: true,
    httponly: true,
    same_site: :lax
end
```

### Step 5: Setup Monitoring

**Install New Relic or similar:**
```ruby
# Gemfile
gem 'newrelic_rpm'

# config/newrelic.yml
# Add your license key
```

**Setup error tracking (Sentry):**
```ruby
# Gemfile
gem 'sentry-ruby'
gem 'sentry-rails'

# config/initializers/sentry.rb
Sentry.init do |config|
  config.dsn = ENV['SENTRY_DSN']
  config.environment = Rails.env
end
```

---

## Troubleshooting Commands

```bash
# Check Rails logs
tail -f log/development.log

# Check Solid Queue jobs
rails console
> SolidQueue::Job.all
> SolidQueue::Job.where(finished_at: nil)  # Pending jobs

# Check what's in Couchbase
rails console
> CouchbaseService.query("SELECT COUNT(*) FROM `hooparr`")

# Check cache size
rails console
> Rails.cache.stats

# Test API adapters
rails console
> service = LiveGameService.new
> service.current_score("0022400123")

# Clear all caches
rails console
> Rails.cache.clear
> SolidQueue::Job.delete_all  # Clear job queue (use with caution!)

# Restart everything
docker restart couchbase
pkill -f bin/dev
./bin/dev
```

---

## Next Steps

After setup is complete:

1. **Review ARCHITECTURE.md** - Understand the system design
2. **Review API_GUIDE.md** - Learn how to integrate ESPN/NBA APIs
3. **Create your first feature** - Start with Home dashboard
4. **Run tests** - Ensure everything works
5. **Deploy to production** - Get it live!

---

## Getting Help

- **Couchbase Issues**: https://forums.couchbase.com
- **Rails Issues**: https://discuss.rubyonrails.org
- **Project Docs**: See other files in `docs/` folder
- **ESPN API**: Check community GitHub repos for unofficial docs

---

## Maintenance

### Weekly Tasks
- Check Solid Queue job status (SolidQueue::Job.count)
- Review error logs
- Monitor cache hit rates
- Check API rate limits

### Monthly Tasks
- Update ESPN cookies (if expired)
- Update dependencies: `bundle update`
- Review Couchbase storage usage
- Backup important data

### As Needed
- Upgrade Couchbase version
- Scale workers if slow
- Add indexes for slow queries
- Optimize cache TTLs
