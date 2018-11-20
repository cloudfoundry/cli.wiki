Before proceeding, please read the Cloud Foundry [Code of Conduct](https://www.cloudfoundry.org/code-of-conduct/)!

# Edge Binaries
*These are the latest edge (nightly) builds of the CF CLI. These are primarily meant for testing purposes only. While these builds have gone through our entire testing pipeline, we cannot promise any form of stability or correctness within these builds.* **Use at your own risk!**

We currently only provide tar'd binaries of our edge builds:

|                  | Mac OS X 64 bit        | Windows 64 bit           | Linux 64 bit           |
| :--------------: | :--------------------: |:-----------------------: | :--------------------: |
| v6 Binaries      | [tgz][binary-v6-macos] | [zip][binary-v6-windows] | [tgz][binary-v6-linux] |
| v7-beta Binaries | [tgz][binary-v7-macos] | [zip][binary-v7-windows] | [tgz][binary-v7-linux] |

# Repositories maintained by the CLI Team
* [cli-plugin-repo](https://github.com/cloudfoundry/cli-plugin-repo/) - Site for hosting plugins
* [CLAW](https://github.com/cloudfoundry/CLAW) - An app to collect download stats on Google Analytics of cf CLI downloads
* [ykk](https://github.com/cloudfoundry/ykk) - Zip/JAR file reader
* [gofileutils](https://github.com/cloudfoundry/gofileutils)
* [go-ccapi](https://github.com/cloudfoundry/go-ccapi)
* [cli-i18n](https://github.com/cloudfoundry/cli-i18n)
* [cli-workstation](https://github.com/cloudfoundry/cli-workstation)

## Related Repositories
* [cloudfoundry/docs-cf-cli](https://github.com/cloudfoundry/docs-cf-cli) - The Documentation team's repo for their concourse pipeline that generates our CLI command ref guide.
* [cloudfoundry/cli-docs-scripts](https://github.com/cloudfoundry/cli-docs-scripts) - The Documentation team's repo containing the CLI command ref guide CSS.
* [slack-attachment-resource](https://github.com/cloudfoundry-incubator/slack-attachment-resource) - CF CLI's concourse resource for scanning files in slack

## Former repositories maintained by the CLI Team
* [cli-acceptance-tests](https://github.com/cloudfoundry/cli-acceptance-tests) - Extensive feature testing in the full-stack environment
* [jibber_jabber](https://github.com/cloudfoundry-attic/jibber_jabber)
* [diego-cli-plugin](https://github.com/cloudfoundry-attic/diego-cli-plugin)
* [cf-cli-improvements](https://github.com/cloudfoundry-attic/CF-CLI-Improvements)
* [tools-cf-plugin](https://github.com/cloudfoundry-attic/tools-cf-plugin)
* [sprout-cli](https://github.com/cloudfoundry-incubator/sprout-cli)
* [diego-enabler](https://github.com/cloudfoundry-attic/Diego-Enabler) - Plugin to batch migrate apps to diego

[binary-v6-linux]: https://cli.run.pivotal.io/edge?arch=linux64&source=github
[binary-v6-macos]: https://cli.run.pivotal.io/edge?arch=macosx64&source=github
[binary-v6-windows]: https://cli.run.pivotal.io/edge?arch=windows64&source=github
[binary-v7-linux]: https://cli.run.pivotal.io/edge?version=v7&arch=linux64&source=github
[binary-v7-macos]: https://cli.run.pivotal.io/edge?version=v7&arch=macosx64&source=github
[binary-v7-windows]: https://cli.run.pivotal.io/edge?version=v7&arch=windows64&source=github