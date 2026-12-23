source "https://rubygems.org"

gem "jekyll", "~> 4.4", ">= 4.4.1"
# Liquid 4 usa bigdecimal, que dejó de ser una gema predeterminada en Ruby 3.4.
gem "bigdecimal"

# Plugins
group :jekyll_plugins do
  gem "jekyll-relative-links"
  gem "jekyll-optional-front-matter"
  gem "jekyll-readme-index"
  gem "jekyll-titles-from-headings"
end

# Windows y JRuby no incluyen archivos de zona horaria, así que los agregamos
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Detección de cambios en Windows
gem "wdm", "~> 0.2", platforms: :windows

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
