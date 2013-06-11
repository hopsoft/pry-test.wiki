## Quick Start

#### 1. Install the gem in your Gemfile

```ruby
group :test do
  gem 'micro_test'
end
```

#### 2. Modify `test/test_helper.rb`

```ruby
ENV["RAILS_ENV"] = "test"
require_relative "../config/environment"
ActiveRecord::Base.logger = Logger.new("/dev/null") # optional
```

#### 3. Write some tests

Now you can add your tests in the appropriate subdirectories under test. For example, if you have a Person model that you wish to test, you could have the following in `test/unit/person_test.rb`:

```ruby
require_relative "../test_helper"

class PersonTest < MicroTest::Test
  test ".initialize" do
    person = Person.new(:name => "Gary Busey")
    assert person.name == "Gary Busey"
  end
end
```

## Async test setup

#### 1. Add db helper methods to `test/test_helper.rb`

```ruby
def reconnect
  return if Thread.current == Thread.main
  ActiveRecord::Base.connection.reconnect!
end

def disconnect
  return if Thread.current == Thread.main
  ActiveRecord::Base.connection.close
end
```

#### 2. Update `before` and `after` hooks in all tests

```ruby
class PersonTest < MicroTest::Test
  before do
    reconnect
  end

  after do
    disconnect
  end
end
```