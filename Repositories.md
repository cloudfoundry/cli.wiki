# Maintained by CLI

## Cloudfoundry
* [cli](https://github.com/cloudfoundry/cli) - Our core product
* [cli-plugin-repo](https://github.com/cloudfoundry/cli-plugin-repo/) - Site for hosting plugins
* [CLAW](https://github.com/cloudfoundry/CLAW) - An app to collect download stats on Google Analytics of cf CLI downloads
* [ykk](https://github.com/cloudfoundry/ykk) - Zip/JAR file reader
* [gofileutils](https://github.com/cloudfoundry/gofileutils)
* [go-ccapi](https://github.com/cloudfoundry/go-ccapi)
* [cli-i18n](https://github.com/cloudfoundry/cli-i18n)
* [cli-workstation](https://github.com/cloudfoundry/cli-workstation)

## Cloudfoundry-Incubator (where we should have any repos - migration in progress)
* [diego-enabler](https://github.com/cloudfoundry-incubator/Diego-Enabler/) - Plugin to batch migrate apps to diego

## Cloudfoundry-Attic (retired, unsupported code)
* [cli-acceptance-tests](https://github.com/cloudfoundry/cli-acceptance-tests) - Extensive feature testing in the full-stack environment
* [jibber_jabber](https://github.com/cloudfoundry-attic/jibber_jabber)
* [diego-cli-plugin](https://github.com/cloudfoundry-attic/diego-cli-plugin)
* [cf-cli-improvements](https://github.com/cloudfoundry-attic/CF-CLI-Improvements)
* [tools-cf-plugin](https://github.com/cloudfoundry-attic/tools-cf-plugin)
* [sprout-cli](https://github.com/cloudfoundry-incubator/sprout-cli)

# Of interest
* [cloudfoundry/cf-acceptance-tests](https://github.com/cloudfoundry/cf-acceptance-tests) - Smoke tests for cloud foundry, they need to pass with new versions of the CLI
* [cloudfoundry/docs-cf-cli](https://github.com/cloudfoundry/docs-cf-cli) - The Documentation team's repo for their concourse pipeline that generates our CLI command ref guide.
* [cloudfoundry/cli-docs-scripts](https://github.com/cloudfoundry/cli-docs-scripts) - The Documentation team's repo containing the CLI command ref guide CSS.
* [cloudfoundry/homebrew-tap](https://github.com/cloudfoundry/homebrew-tap) - Created by the CLI team but handed over to the Toolsmiths because it's meant for any CFF tool. (See 13 Oct 2016 on #toolsmiths on Slack)

# Adding a new repo

* Email ask to setup the Pivotal Tracker github integration (used to create tracker comments when commits contain story number)
* Update the [cfgitbot-config](https://github.com/pivotal-cf/cfgitbot-config) to include the new repo (used to mirror Github/Tracker issues/PRs/comments)
* Verify dreddbot has been added as a webhook/collaborator (used to enforce CLAs on PRs)
* Add LICENSE file (copy from http://www.apache.org/licenses/LICENSE-2.0.txt, inclusion of Appendix is optional)
* Add NOTICE file. Instructions to link to when available. See our other CLI repo's for now.
