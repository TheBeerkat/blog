source "https://rubygems.org"

# Force Dokploy/Nixpacks to use the stable 3.3.7 pre-built binary
ruby "3.3.7"

gem "jekyll", "~> 4.4.1"
gem "minima", "~> 2.5"

# Jekyll needs webrick to run the local server in Ruby 3.x
gem "webrick", "~> 1.8"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
  gem "jekyll-seo-tag" # Added this for the Geohot/SEO look
end

# Windows compatibility (Safe to keep if you ever switch machines)
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]
