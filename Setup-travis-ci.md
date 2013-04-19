#### How to setup [Travis CI](https://travis-ci.org/) integration with MicroTest.

Create a Rakefile at the root of your project that looks something like this.

```ruby
task :default => [:test]

task :test do
  exec "bundle exec mt"
end
```

Follow the [instructions](http://about.travis-ci.org/docs/user/getting-started/) on the Travis CI site for the remaining configuration.