"Two Jobs is for Two People"
* Each command does one thing, keep the API as naked as possible
* Push as many data validations as possible up to the Cloud Controller
* The exception is "The Golden On Ramp" where `login` and `push` are the two things every developer wants to do so the cli helps you out

Written to be Scripted
* Return Codes: 0 for success or no action needed to be taken, 1 if there was an error
* Idempotent: If no action needed to be taken, we'll warn you, but return successfully to enable you script to be run over and over again. 
* Can use any command without interaction: Every command offers a flags for all of the needed inputs.

Getting Your Hands Dirty
* Prefer copy/paste to meta-programming. One of the things we learned from the Ruby CLI is that it is possible to go too far with code re-use, to a point where dealing with an exceptional command or API endpoint is challenging. It also impacts readability and discoverability - we've already had several commands added by the community that matched our expectations thanks to the simple style. 