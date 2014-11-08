#### How to setup [Travis CI](https://travis-ci.org/) integration with MicroTest.

Create a Rakefile at the root of your project that looks something like this.

```ruby
# Rakefile
require "bundler/gem_tasks"

task :test do
  exec "bundle exec mt"
end

task :default => :test
```

Follow the [instructions](http://docs.travis-ci.com/user/languages/ruby/) on the Travis CI site for the remaining configuration.