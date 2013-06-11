## Quick Start

#### 1. Add MicroTest to your Gemfile

```ruby
# Gemfile
group :test do
  gem 'micro_test'
end
```

#### 2. Update test_helper.rb

```ruby
# test/test_helper.rb
ENV["RAILS_ENV"] = "test"
require_relative "../config/environment"
ActiveRecord::Base.logger = Logger.new("/dev/null") # optional
```

#### 3. Write some tests

Now you can add your tests in the appropriate subdirectories under test. For example, if you have a Person model that you wish to test, you could have the following in `test/unit/person_test.rb`:

```ruby
# test/unit/person_test.rb
require_relative "../test_helper"

class PersonTest < MicroTest::Test
  test ".initialize" do
    person = Person.new(:name => "Gary Busey")
    assert person.name == "Gary Busey"
  end
end
```

## Async test setup

#### 1. Update the Rails environment to be threadsafe

```ruby
# config/environments/test.rb
Example::Application.configure do
  config.threadsafe!
  config.eager_load_paths += %W(
    #{config.root}/lib
    #{config.root}/app/models/concerns
  )
end
```

#### 2. Add some test helper methods

```ruby
# test/test_helper.rb
def reconnect
  return if Thread.current == Thread.main
  ActiveRecord::Base.connection.reconnect!
end

def disconnect
  return if Thread.current == Thread.main
  ActiveRecord::Base.connection.close
end
```

#### 3. Update `before` and `after` hooks in all tests

```ruby
# test/unit/person_test.rb
class PersonTest < MicroTest::Test
  before do
    reconnect
  end

  after do
    disconnect
  end
end
```