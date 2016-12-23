Follow this checklist for every command we refactor:

### Before working on the command:
- [ ] Confirm with the PM that the command does what you expect it
- [ ] Add integration tests

### While working on the command:
- [ ] Wrap any flavor text in a Flavor text function.
- [ ] Is this the best set of API requests to make? Take time to talk to CAPI team as necessary.
- [ ] CC Client requests always return back errors and warnings array

### After working on the command:
- [ ] Confirm idempotence of command - Always exit 0 if action has already occurred/Warn as necessary
- [ ] Confirm that the command does not have any user interaction by default (excluding destructive actions like `delete`)
- [ ] Internationalized text is properly outputted - **If new text is similar to old text, make it the same so we maintain the translation**
- [ ] GoDoc is added to all Public Commands/Variables
- [ ] code review previous implementation to make sure nothing was missed in the refactor

Useful links:
* https://github.com/concourse/fly
* https://github.com/concourse/go-concourse