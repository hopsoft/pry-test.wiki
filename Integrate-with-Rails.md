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