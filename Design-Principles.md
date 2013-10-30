# Announcing Cloud Foundry CLI 6.0.0rc1
You can find our new [Cloud Foundry CLI, written in Go on github](https://github.com/cloudfoundry/cli).

## A complete rewrite, and yes, we changed things
We hadn't been happy with the [Ruby CLI](https://github.com/cloudfoundry/cf) for a while. The biggest problems were that it was hard to test drive, that it was hard to understand, and hard to make changes. It was time for a rewrite. We also wanted to stay sensitive to the feedback we had received from the community and incorporate those learnings in to the new CLI. This means that the command names changed as did the arguments and output, but the functionality of being able to interact with your cloud is still there and then some. 

We decided to aim for a CLI that was easily scriptable so you can use it as part of your deploy scripts. This means that one command does one thing, and you can use it without being prompted for input. We also put a significant amount of effort in to an experience Ted calls "The Golden On-Ramp", meaning that the first-time users who need to login and push a new app receive help getting up and running. And lastly, we made it easy for you to get in, see what's going on in the code and submit your own commands via Github pull requests.  

## Why we picked Golang
One of the pain points around the Ruby CLI was that it was really easy to distribute to other Ruby developers, but painful otherwise. It relied on Rubygems, which required Ruby, and a compiler, and none of that ships on a Windows box. Even on a Mac the Ruby that shipped until Mavericks was an unsupported version. We worked around some of this using the ocra gem to package up the Ruby CLI in to a Windows binary, but we wanted something better. 

Meanwhile, Golang has been gaining traction as a language that is designed for highly concurrent applications. Within Cloud Foundry we've already got several components that are written in Go, namely the router, and we're working on more. Making Go a language we already know, and it has the added advantage of cross-compiling biniaries so we don't have to spin up boxes for Windows and Linux just to build.

## "Two Jobs is for Two People"
* Each command does one thing, keep the API as naked as possible
* Push as many data validations as possible up to the Cloud Controller
* The exception is "The Golden On Ramp" where `login` and `push` are the two things every developer wants to do so the cli helps you out

## Written to be Scripted
* Return Codes: 0 for success or no action needed to be taken, 1 if there was an error
* Idempotent: If no action needed to be taken, we'll warn you, but return successfully to enable you script to be run over and over again. 
* Can use any command without interaction: Every command offers a flags for all of the needed inputs.

## What's missing
* Plugins
* Manifests

## Getting Your Hands Dirty
* Prefer copy/paste to meta-programming. One of the things we learned from the Ruby CLI is that it is possible to go too far with code re-use, to a point where dealing with an exceptional command or API endpoint is challenging. It also impacts readability and discoverability - we've already had several commands added by the community that matched our expectations thanks to the simple style. 