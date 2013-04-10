#### How to setup [Travis CI](https://travis-ci.org/) integration with MicroTest.

Create a Rakefile at the root of your project that looks something like this.

```ruby
require "bundler/gem_tasks"

task :default => [:test]

task :test do
  output = `bundle exec mt`
  puts output
  exit output.index(/tests\sfinished.*failed/).nil?
end
```

Note: *The pattern we look for is dictated by the formatter used when running the tests. In this case, we are using the default formatter.*

Follow the [instructions](http://about.travis-ci.org/docs/user/getting-started/) on the Travis CI site for the remaining configuration.