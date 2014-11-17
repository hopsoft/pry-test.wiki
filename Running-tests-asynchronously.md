To run your tests in parallel, simply pass the async flag to the runner.

```sh
pry-test --async /path/to/test/dir
```

Remember to protect any shared state just as you would in any multi-threaded program.
PryTest provides a way for you do this via synchronize blocks. Here's an example.

```ruby
shared_data = {}

class TestStuff < PryTest::Test
  
  test "mutate data foobar" do
    synchronize do
      shared_data[:foo] => :bar
      assert shared_data[:foo] == :bar
    end
  end

  test "mutate data boobaz" do
    synchronize do
      shared_data[:foo] = :baz
      assert shared_data[:foo] == :baz
    end
  end

end
```