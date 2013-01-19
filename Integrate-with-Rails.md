Including MicroTest in your Rails application requires two steps.

1. Install the gem in your Gemfile

```ruby
group :test do
  gem 'micro_test'
end
```

2. Create a `test` folder with the file `test_helper.rb`

```ruby
ENV["RAILS_ENV"] = "test"
require File.expand_path('../../config/environment', __FILE__)
require 'micro_test'
```

Now you can add your tests in the appropriate subdirectories under test. For example, if you have a Person model that you wish to test, you could have the following in `test/models/person_test.rb`:

```ruby
require File.expand_path('../../test_helper', __FILE__)

class PersonTest < MicroTest::Test
  test ".initialize" do
    person = Person.new(:name => "Gary Busey")
    assert person.name == "Gary Busey"
  end
end
```