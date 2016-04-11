This style guide will hopefully help you when writing code in the CLI codebase.

## Committing

Commit messages should follow the structure laid out by [Tim Pope](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) (and similarly by [Linus Torvalds](https://github.com/torvalds/subsurface/blob/master/README#L88)):

> Here’s a model Git commit message:
> 
>     Capitalized, short (50 chars or less) summary
>     
>     More detailed explanatory text, if necessary.  Wrap it to about 72
>     characters or so.  In some contexts, the first line is treated as the
>     subject of an email and the rest of the text as the body.  The blank
>     line separating the summary from the body is critical (unless you omit
>     the body entirely); tools like rebase can get confused if you run the
>     two together.
>     
>     Write your commit message in the imperative: "Fix bug" and not "Fixed bug"
>     or "Fixes bug."  This convention matches up with commit messages generated
>     by commands like git merge and git revert.
>     
>     Further paragraphs come after blank lines.
>     
>     - Bullet points are okay, too
>     
>     - Typically a hyphen or asterisk is used for the bullet, followed by a
>     	single space, with blank lines in between, but conventions vary here
>     
>     - Use a hanging indent

## Production Code

#### Named return args

Much of the production code uses named return args ("naked" returns). Named return args are frowned upon as they make the code harder to read and understand. Additionally, named return args can introduce hard-to-track-down bugs. See [1b103e7](https://github.com/cloudfoundry/cli/commit/1b103e7bd4039e978a76154de442b65582375a98) for an example of removing named return args.

#### apiErr

This ill-named error variable should be removed whenever you come across it. It's often used when the error doesn't come from an API call, and makes for non-standard looking code. `apiErr` should be renamed to `err`.

#### Hand-written JSON

Much of the code that interacts with the `v2` API uses hand-written JSON. This is a bad practice as Go has native support for marshaling structs into JSON. Whenever modifying a method which constructs hand-written JSON, consider creating a struct instead and using `json.Marshal` to get a JSON representation of it.

#### golint errors prevalent in the code

There are many `golint` errors in the codebase. Here's a list of things to not do as to not add further errors.

* Don't use ALL_CAPS for constant names (if it must be exported, use CamelCase)
* Don't return unexported structs
* Don't use underscores in package names (e.g. package_name -> packagename)
* Don't add stuttering (e.g package application.Application)

## Test Code

#### General test structure

The top-level `Describe` should have a description of the struct under test. Each `Describe` within it should be for a method under test:

```
var _ = Describe("ExportedStruct", func() {
	Describe("ExportedMethod", func() {
		It("does things", func() {
		})
	})
})
```

Every `Context` should have a `BeforeEach` that sets up the context as described. If there is no `BeforeEach` immediately following the `Context`, there `Context` should be removed. Contexts should not be used for arbitrarily grouping `It` lines.

`Context` descriptions should begin with "when" and should describe, optimally, a single situation covered by the contents of the `BeforeEach`, e.g. 

```
Context("when there is an error finding the user", func() {
	BeforeEach(func() {
		userRepo.FindReturns(models.User{}, errors.New("an-error"))
	})
})
```

Nesting of contexts is not only acceptable, but encouraged.

#### Replace `Ω` with `Expect`

Using `Ω` from Gomega as syntactic sugar for `Expect` is the old way of writing tests. Whenever you encounter a `Ω` in test, replace it with `Expect`.

#### Use `NotTo` instead of `ToNot`

Team preference.

#### Use Counterfeiter fakes
We use the [Counterfeiter](https://github.com/maxbrunsfeld/counterfeiter) to generate interface fakes. When we add new interfaces, we should add the following comment **two lines above** the interface:

```
//go:generate counterfeiter . Foo

type Foo interface {
....
}
```

When creating these fakes in tests, we prefer to generate the right hand assignment using the `new` keyword as opposed to the `StructName{}` style.

```
var fake FakeFoo
fake = new(FakeFoo)
```

#### API tests

The CLI project was begun prior to [ginkgo](https://github.com/onsi/ginkgo) having many of the things it has today, like `ghttp.Server`. This means there are many API  tests that use a hand-rolled test HTTP server, `testnet.Server`.

No additions or modifications should be made to anything within the testnet package; instead any test which uses `testnet` that needs to be modified (or added) should use `ghttp.Server`.

It is a goal to get rid of `testnet` eventually, and the only way for this to happen is to stop adding new tests that use it and to remove old tests that use it.

See [d2add9](https://github.com/cloudfoundry/cli/commit/d2add9efc327f86823fdfbf27556b57e4b30c387) for an example of switching a `testnet.Server` test to use `ghttp.Server`. Read the `ghttp.Server` [documentation](https://onsi.github.io/gomega/#ghttp-testing-http-clients) for more information.

#### Unit Tests for Commands

Many of the unit tests for the commands go above and beyond unit testing, as the test harness attempts to duplicate what happens in `main()` when running the command.

This can be seen in any test which uses `testcmd.RunCliCommand()`. These tests assert only high-level things about the command's operation, which makes writing meaningful unit tests impossible. For example, it's not possible to write a unit test that says, given a specific targeted CC API verion, the test should (or should not) return a specific Requirement. The test harness will simply return true or false when running `Requirements()` on the command, which isn't even how the production code works (it presently `panic`s). See [bd7f241](https://github.com/cloudfoundry/cli/commit/bd7f24132ddd5dea9b3d8c2a305f2eea36f7ce42) for an example of how to rewrite tests that use `testcmd.RunCliComand()` to be proper unit tests.

#### Dot imports in tests

Many tests currently use dot imports of the packages under test. This makes it hard to find the definition of structs within the package under test (in vim-go at least), and also makes it hard to see which structs come from the package under test. It's a `golint` error to use dot imports in production code, as well, so I consider it bad practice to do so in tests. Yes, `ginkgo generate` gives you the dot import by default, but it should be removed.

The only dot imports that should exist should be for ginkgo and gomega, and other test harness packages, like :

```
. "github.com/cloudfoundry/cli/testhelpers/matchers"
. "github.com/onsi/ginkgo"
. "github.com/onsi/gomega"
```

## Notes

#### Refactoring

There is a lot of untested, or poorly tested code in the codebase. An example of this is the Create/Update/DeleteResource methods on `net.Gateway`. The unit tests for these methods don't nearly cover what the methods actually do, and it is only by chance that there is an acceptance test that covers the polling portion of those methods.

You should be very, very careful about doing any sort of refactoring, even when there are unit tests in place, as the unit tests may not be up to snuff. To check whether you can rely on the unit tests for something, you should try commenting out or breaking the code you'd like to refactor, then run the tests. If nothing fails, walk away.

#### CLI Acceptance Tests

CLI Acceptance Tests ("GATS") is the high-level acceptance test suite for the CLI. It is sorely lacking in test coverage. You should always be thinking of adding tests to it. A good example of adding a test to this suite is when you want to perform a major refactoring of code which will require deleting all or many of the existing unit tests. The only way to ensure the CLI still works the way it used to after your refactoring is if there is a higher level test that covers the way it works.

An example of writing an acceptance test to cover a major refactoring can be found [here](https://github.com/cloudfoundry/cli-acceptance-tests/commit/e42c027b5201317b17bde9d667d2176aed01cf2b). These tests made [this](https://github.com/cloudfoundry/cli/commit/085c8f4006672141a464bbe4bd0069b6296db0d9#diff-56) refactoring possible.

#### Test pollution

Many tests rely on test pollution to run properly. A lot of this was removed to allow the tests to be run in parallel, but some of it still remains. An example of this is command tests that rely on the global `command_registry.Commands` variable. It's desirable to remove any test pollution when you come across it, if possible, and not to add any test pollution.

If you have multiple tests that generate a file in a top-level `BeforeEach`, for example, the filename should be made unique. See an example of using unique filenames in [bb9800f](https://github.com/cloudfoundry/cli/commit/bb9800ff7ceed136c1d7e95cb66a8448095718ca#diff-1).