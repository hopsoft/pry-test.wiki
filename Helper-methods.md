If you use meta programming techniques in your tests, MicroTest can be a bit confusing until you understand what's going on.

MicroTest wraps each individual test method inside a class. This is how it supports asynchronous test runs.

But it means that helper methods implemented like the example below will not work.

```ruby
class ExampleTest < MicroTest::Test

  def my_helper_method(num)
    assert num <= 10
  end

  test "less than or equal to 10" do
    10.times { |i| my_helper_method(i) }
  end

end
```

Instead you need to create helper functionality outside of the test like so.

```ruby
class Helper
  attr_reader :test

  def initialize(test)
    @test = test
  end

  def my_helper_method(num)
    test.assert num <= 10
  end
end
```

Then integrate it into your tests.

```ruby
class ExampleTest < MicroTest::Test

  before do
    @helper = Helper.new(self)
  end

  test "less than or equal to 10" do
    10.times { |i| @helper.my_helper_method(i) }
  end

end
```

The mixin technique is certainly heavier, but its a small price to pay for asynchronous test run capability.

