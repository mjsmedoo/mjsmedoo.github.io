source "https://rubygems.org"

# GitHub Pages gem: pins Jekyll and every plugin to the exact versions
# GitHub Pages uses, so the local preview matches the live site.
# https://github.com/github/pages-gem
gem "github-pages", "~> 232", group: :jekyll_plugins

group :jekyll_plugins do
  gem "jekyll-include-cache"   # needed by the Minimal Mistakes remote theme
end

# Link checker run by .github/workflows/check-links.yml
group :test do
  gem "html-proofer", "~> 5.0"
end

# Windows and JRuby do not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]

# Ruby 3+ no longer ships webrick, which `jekyll serve` needs.
gem "webrick", "~> 1.8"
