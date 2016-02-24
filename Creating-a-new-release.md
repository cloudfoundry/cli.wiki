1. Confirm that you have working code. 
1. Tag our code by running the bin/bump-version script. EXAMPLE: `bin/bump-version minor`
1. Update CHANGELOG.md with the release notes. Use, e.g., `bin/generate-changelog v6.2.0 v6.3.0`.
1. Run `bin/commit-version-bump` to add the CHANGELOG to the tagged version bump.
1. Push latest tags with `git push --tags`
1. Push the bump commit 
1. Wait for Concourse to run the `publish-final-release` job.
1. Sign the OSX installer manually:
  * Download the newly-published, unsigned installer from S3 (LastPass: aws ci, S3 bucket: go-cli/$RELEASE_TAG)
  * Get [xar 1.6.1](http://mackyle.github.io/xar/)
  * Follow [these](https://mackyle.github.io/xar/howtosign.html) steps, using the keys from the cli-ci repo.
          
          $ f=~/Downloads/cf-cli-installer_6.11.2_osx.pkg 
          $ xar --sign -f $f \
              --digestinfo-to-sign digestinfo.dat \
              --sig-size `cat ~/workspace/cli-ci/certs/siglen.txt` \
              --cert-loc ~/workspace/cli-ci/certs/Developer\ ID\ Installer_\ Cloudfoundry.org\ Foundation\,\ Inc\ \(ZS92ETKJX7\).cer \
              --cert-loc ~/workspace/cli-ci/certs/Developer\ ID\ Certification\ Authority.cer
          
          $ openssl rsautl -sign \
              -inkey ~/workspace/cli-ci/certs/developer-id-installer-private-key.pem \
              -in digestinfo.dat \
              -out signature.dat
          $ xar --inject-sig signature.dat -f $f
          $ pkgutil --check-signature $f
  * Replace the unsigned installer on S3 with the new, signed installer
1. Update the [CLAW](https://github.com/cloudfoundry/CLAW). Update the manifest in the CLAW repo if you have not already to include the User-Provided configuration for Google Analytics (use `cf env claw`) to get these. Inside the code for claw.rb, add the new version to the list of available versions. Then, use the [zero-downtime-push](https://github.com/concourse/autopilot) plugin to push the new version to github and run.pivotal.io: `cf zero-downtime-push claw -f manifest.yml`
1. Create the release notes. Run 'bin/generate-release-notes' to create the links to the installers for the GitHub release notes. Append under "CHANGELOG" the release notes from the PM. Confirm the links to the CLAW work correctly.
1. Update the brew formula.  Check out the cloudfoundry homebrew tap at https://github.com/cloudfoundry/homebrew-tap, and modify the link to the CLI in the cf-cli formula, bump the version number, and update the SHA1 with the SHA1 of the latest tarball.
1. Update the [plugin-example](https://github.com/cloudfoundry/cli/tree/master/plugin_examples) README.md and CHANGELOG.md with the latest plugin changes