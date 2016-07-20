Follow this checklist for every command we refactor:

### Before working on the command:
- [ ] Confirm with the PM that the command does what you expect it
- [ ] Add integration tests into GATs

### While working on the command:
- [ ] Wrap any flavor text in a Flavor text printer
- [ ] Is this the best set of API requests to make? Take time to talk to CAPI team as necessary.
- [ ] CC Client requests always return back errors and warnings array

### After working on the command:
- [ ] Confirm idempotence of command - Always exit 0 if action has already occurred/Warn as necessary
- [ ] Confirm that the command does not have any user interaction by default (excluding destructive actions like `delete`)
- [ ] Internationalized text is properly outputted

Useful links:
* https://github.com/challiwill/demo-cli gives an example of how to handle **custom help** and how to load in **translation files**
* https://github.com/GarfieldIsAPhilosopher/furious-seven gives an example of how to break commands into **separate command structs** and pass along if the command is not found, and how to extract appropriate strings from **struct tags wiht 18n4go**

* https://github.com/cloudfoundry/cfdot 
* https://github.com/concourse/fly
* new bosh cli