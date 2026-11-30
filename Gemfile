# frozen_string_literal: true

source "https://rubygems.org"

gemspec

gem "bundler-audit", require: false if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("2.6")
gem "irb"
# minitest 6 requires Ruby >= 3.2; older Rubies fall back to minitest 5.
if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("3.2")
  gem "minitest", "~> 6.1"
else
  gem "minitest", "~> 5.0"
end
gem "rake", "~> 13.0"
gem "rbs"
gem "rubocop", "~> 1.21"
gem "rubocop-minitest"
gem "rubocop-rake"
