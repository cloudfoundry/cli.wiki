# Active

## Support Diego
   * Continue to support DEA backed apps
   * Warn when commands are not applicable to target app
   * Provide a plugin to support users transitioning from DEA to Diego
   * Support Docker push
   * Support Window (Garden Windows) push
   * Radiate changes to the community

## Improve CI
  * Move to concourse
  * Publicize concourse dashboard
  * Radiate code metrics
  * Integrate Pull requests into CI
  * [New CI plan](CI plan)

## Improve Onboarding
  * Simple processes for onboarding new Core Committers
  * Improve tooling to reduce uptake friction (simpler, more obvious tooling)

## Explore distributed committer model
  * Allow participants from multiple time zones
  * Find great ways to communicate with, and include, developers spread across the globe.

[Discussion here](Distributed Committer Model)

----
# Long Term

  * Support declarative (manifest based) deployments
  * Support imperative (command based) deployments
  * Treat and document both imperative and declarative as valuable
  * Support third-party development in PRs and Plugins
  * Improve transparency of the project to the public, 3rd party developers and users
  * Support the distributed committer model

## Commands: Easy to reason about, Easy to Implement
  * Commands do not require a lot of touch points to implement
  * You can easily read an existing command to implement a new one
  * Clear documentation on implementing and testing a command
  * Rentrent, Reusable and Concurrent
  * Support scripting deployments

## Manifest
Getting the manifest to support declarative deployments 
  * Designed to use YAML Idioms
  * Deprecate default keys in favor of YAML idioms such as `Merge` and `Alias`
  * Well documented for new users and power users
  * Simple templates to support an imperative/declarative mix
  * Capable of declaratively replacing most commands
  * Lint to help discover errors in the declaration
  * Maintain support for user defined keys
    * Extensible for app developers
    * Extensible for plugin developers

## CI
  * Transparent status (public radiator)
  * Support for acceptance tests against pull requests

## Code quality
  * Maintain consistent syntax
  * Maintain consistent design patterns
  * Radiate code quality and test coverage metrics
  * Document accepted syntax and design

## UX
  * Use user testing and feedback to shape the product

## Orientation and Transparency
  * Keep the wiki goals up to date
