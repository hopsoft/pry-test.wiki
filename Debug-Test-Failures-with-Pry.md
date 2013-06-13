<br />
Pry integration is a key feature designed to change the way you think about testing.

Here's a simple demo. http://showterm.io/a1553dc907392ea8bec53#fast

## Gemfile considerations

Pry testing has a dependency on the following gems.

* pry
* pry-stack_explorer

When these gems get of sync they can cause problems for MicroTest's Pry workflow.
Fortunately there is an easy solution to ensure they are always in sync.

Simply update your Gemfile so it **only** requires the pry-stack_explorer gem.
This will ensure that the correct version of pry gets installed.

```ruby
# Gemfile
# gem "pry" No need to specify the pry gem
gem "pry-stack_explorer"
```

Finally, you may need to run your tests using `bundle exec`

```shell
bundle exec mt --pry /path/to/test/dir
```

## Gem conflicts

Some gems, such as pry-exception_explorer can cause problems with the Pry workflow.
For guaranteed compatibility, you must remove all Pry related gems (other than pry-stack_explorer) in your Gemfile. As noted above.

## Unhandled exceptions

The Pry workflow only starts a pry session on assertion failures.
Unhandled exceptions will kill the test run. 
This is intentional and designed to force developers into cleaning up broken tests.

### pry-rescue

If you would rather drop into a pry session when unhandled exceptions occur, run your tests with [pry-rescue](https://github.com/ConradIrwin/pry-rescue).

Simply add pry-rescue to your Gemfile.

```ruby
gem "pry-stack_explorer"
gem "pry-rescue"
```

Then run your tests with this command.

```shell
bundle exec rescue $(bundle show micro_test)/bin/mt --pry /path/to/test/dir
```

### Happy testing!