Creating a Rake task to run tests is pretty simple. Just update your Rakefile to look something like this.

```ruby
require "bundler/gem_tasks"

task :test do
  exec "bundle exec mt"
end

task :default => :test
```