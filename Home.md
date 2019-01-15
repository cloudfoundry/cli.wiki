Before proceeding, please read the Cloud Foundry [Code of Conduct](https://www.cloudfoundry.org/code-of-conduct/)!

# Edge Binaries
_These are the latest edge (nightly) builds of the CF CLI.
These are primarily meant for testing purposes only.
While these builds have gone through our entire testing pipeline,
we cannot promise any form of stability or correctness within these builds._
**Use at your own risk!**

**Important Note**: The CF CLI v7-beta binaries are currently in the process of development and are therefore dynamic in nature - features and commands are subject to change. We welcome feedback on the beta releases - reach us via email (cf-cli-eng@pivotal.io) or on Cloud Foundry Slack (#v3-acceleration-team). 

We currently only provide tar'd binaries of our edge builds:

|                  | Mac OS X 64 bit        | Windows 64 bit           | Linux 64 bit           |
| :--------------: | :--------------------: |:-----------------------: | :--------------------: |
| v6 Binaries      | [tgz][binary-v6-macos] | [zip][binary-v6-windows] | [tgz][binary-v6-linux] |
| v7-beta Binaries | [tgz][binary-v7-macos] | [zip][binary-v7-windows] | [tgz][binary-v7-linux] |

# Repositories maintained by the CLI Team
* [cli-plugin-repo][] -
    Site for hosting plugins
* [CLAW][] -
    An app to collect download stats on Google Analytics of cf CLI downloads
* [ykk][] -
    Zip/JAR file reader
* [gofileutils][]
* [go-ccapi][]
* [cli-i18n][]
* [cli-workstation][]

## Related Repositories
* [cloudfoundry/docs-cf-cli][] -
    The Documentation team's repo for their concourse pipeline that generates our CLI command ref guide.
* [cloudfoundry/cli-docs-scripts][] -
    The Documentation team's repo containing the CLI command ref guide CSS.
* [slack-attachment-resource][] -
    CF CLI's concourse resource for scanning files in slack

## Former repositories maintained by the CLI Team
* [cli-acceptance-tests][] -
    Extensive feature testing in the full-stack environment
* [jibber_jabber][]
* [diego-cli-plugin][]
* [cf-cli-improvements][]
* [tools-cf-plugin][]
* [sprout-cli][]
* [diego-enabler][] -
    Plugin to batch migrate apps to diego

[CLAW]: https://github.com/cloudfoundry/CLAW
[binary-v6-linux]: https://cli.run.pivotal.io/edge?arch=linux64&source=github
[binary-v6-macos]: https://cli.run.pivotal.io/edge?arch=macosx64&source=github
[binary-v6-windows]: https://cli.run.pivotal.io/edge?arch=windows64&source=github
[binary-v7-linux]: https://cli.run.pivotal.io/edge?version=v7&arch=linux64&source=github
[binary-v7-macos]: https://cli.run.pivotal.io/edge?version=v7&arch=macosx64&source=github
[binary-v7-windows]: https://cli.run.pivotal.io/edge?version=v7&arch=windows64&source=github
[cf-cli-improvements]: https://github.com/cloudfoundry-attic/CF-CLI-Improvements
[cli-acceptance-tests]: https://github.com/cloudfoundry/cli-acceptance-tests
[cli-i18n]: https://github.com/cloudfoundry/cli-i18n
[cli-plugin-repo]: https://github.com/cloudfoundry/cli-plugin-repo/
[cli-workstation]: https://github.com/cloudfoundry/cli-workstation
[cloudfoundry/cli-docs-scripts]: https://github.com/cloudfoundry/cli-docs-scripts
[cloudfoundry/docs-cf-cli]: https://github.com/cloudfoundry/docs-cf-cli
[diego-cli-plugin]: https://github.com/cloudfoundry-attic/diego-cli-plugin
[diego-enabler]: https://github.com/cloudfoundry-attic/Diego-Enabler
[go-ccapi]: https://github.com/cloudfoundry/go-ccapi
[gofileutils]: https://github.com/cloudfoundry/gofileutils
[jibber_jabber]: https://github.com/cloudfoundry-attic/jibber_jabber
[slack-attachment-resource]: https://github.com/cloudfoundry-incubator/slack-attachment-resource
[sprout-cli]: https://github.com/cloudfoundry-incubator/sprout-cli
[tools-cf-plugin]: https://github.com/cloudfoundry-attic/tools-cf-plugin
[ykk]: https://github.com/cloudfoundry/ykk
