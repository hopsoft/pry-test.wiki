Creating a Rake task to run tests is pretty simple. Just update your Rakefile.

```ruby
require "bundler/gem_tasks"

task :test do
  exec "bundle exec pry-test"
end

task :default => :test
```