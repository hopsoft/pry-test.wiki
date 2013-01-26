<br />
**MicroTest** resists the feature bloat of complex assertion and expectation libraries and instead focuses on a new workflow. In fact, Pry integration is a key feature designed to change the way you think about testing.

## Whip your test suite into shape faster

I'm not sure about you, but my workflow with other test frameworks goes something like this.

1. Write a failing test.
1. Write the code necessary for the test to pass.
1. Deploy with confidence.
1. Refactor a different part of the codebase &amp; discover that I just broke the test mentioned above.
1. Review the test failure message and try to figure out what's going on.
1. If the solution isn't obvious, add a few strategically placed `puts` statements.
1. If I still can't figure it out, add `binding.pry` in a couple of spots and start debugging.
   
The last few steps can be quite time consuming.
**MicroTest** with `--pry` skips these steps and starts the debugging process immediately.

Here's a simple demo. http://showterm.io/a1553dc907392ea8bec53#fast