<br />
Pry integration is a key feature designed to change the way you think about testing.
Here's a simple demo. http://showterm.io/a1553dc907392ea8bec53#fast

## Gemfile considerations

Pry testing has a dependency on the following gems.

* pry
* pry-stack_explorer

When these gems get out of sync they can cause problems for MicroTest's Pry workflow.

Fortunately there's an easy solution to ensure they are always in sync.
Simply update your Gemfile so pry and pry-stack_explorer do not specify a version.
This will ensure that the correct version of pry is installed.

```ruby
# Gemfile
gem "pry"
gem "pry-stack_explorer"
```

Then update your gems.

```shell
bundle update
```

Finally, run tests with bundler.

```shell
bundle exec mt --pry /path/to/test/dir
```

## Gem conflicts

Some gems, such as pry-exception_explorer can cause problems with the Pry workflow.
For guaranteed compatibility, you must remove all Pry related gems (other than pry & pry-stack_explorer) in your Gemfile. As noted above.

### Happy testing!