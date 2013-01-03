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

Instead you need to mix-in helper functionality into each individual test wrapper like so.

```ruby
class ExampleTest < MicroTest::Test

  module Helper
    def my_helper_method(num)
      assert num <= 10
    end
  end

  before do
    self.class.send(:include, Helper) unless is_a?(Helper)
  end

  test "less than or equal to 10" do
    10.times { |i| my_helper_method(i) }
  end

end
```

The mixin technique is a bit heavier, but its a small price to pay for asynchronous test run capability.

