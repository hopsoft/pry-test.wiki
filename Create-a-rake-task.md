Creating a Rake task to run tests is pretty simple.

For a project structure like this.

```
- my_project
 |- Rakefile
 |- test
   |- bar_test.rb
   |- foo_test.rb
```

Setup the Rake task like this.

```ruby
# Rakefile
desc "Run the tests."
task :test do
  Dir[File.join(File.dirname(__FILE__), "test", "**", "*.rb")].each do |path|
    require path
  end

  require File.join(`bundle show micro_test`.strip, "lib", "micro_test", "formatters" "mt")
  MicroTest::Runner.new(MicroTest::Formatter.new).run
end
```