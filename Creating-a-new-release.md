1. Confirm that you have working code. 
1. Tag our code by running the bin/bump-version script. EXAMPLE: `bin/bump-version minor`
1. Update CHANGELOG.md with the release notes. Use, e.g., `bin/generate-changelog v6.2.0 v6.3.0`.
1. Run `bin/commit-version-bump` to add the CHANGELOG to the tagged version bump.
1. Push latest tags with `git push --tags`
1. Push the bump commit 
1. Wait for the build to go green.  If it does, then the "build and release" job should notice the tag and create the appropriate assets in the releases directory on S3.
1. Sign the OSX installer manually:
  * Download the newly-published, unsigned installer from S3 (LastPass: aws ci, S3 bucket: go-cli/$RELEASE_TAG)
  * Get [xar 1.6.1](http://mackyle.github.io/xar/)
  * Follow [these](https://mackyle.github.io/xar/howtosign.html) steps:

          $ : | openssl dgst -sign developer-id-installer-private-key.pem -binary | wc -c > siglen.txt
          $ xar --sign -f cf-cli-installer_6.15.0_osx.pkg \
                --digestinfo-to-sign digestinfo.dat \
                --sig-size `cat siglen.txt` \
                --cert-loc Developer\ ID\ Installer_\ Cloudfoundry.org\ Foundation\,\ Inc\ \(ZS92ETKJX7\).cer \
                --cert-loc Developer\ ID\ Certification\ Authority.cer
            
          $ openssl rsautl -sign -inkey developer-id-installer-private-key.pem -in digestinfo.dat -out signature.dat
          $ xar --inject-sig signature.dat -f cf-cli-installer_6.15.0_osx.pkg

  * Verify the new installer is signed correctly: `pkgutil --check-signature signed-installer.pkg`
  * Replace the unsigned installer on S3 with the new, signed installer
1. Update the [CLAW](https://github.com/cloudfoundry/CLAW). Update the manifest in the CLAW repo if you have not already to include the User-Provided configuration for Google Analytics (use `cf env claw`) to get these. Inside the code for claw.rb, add the new version to the list of available versions. Then, use the [zero-downtime-push](https://github.com/concourse/autopilot) plugin to push the new version to github and run.pivotal.io: `cf zero-downtime-push claw -f manifest.yml`
1. Create the release notes. Run 'bin/generate-release-notes' to create the links to the installers for the GitHub release notes. Append under "CHANGELOG" the release notes from the PM. Confirm the links to the CLAW work correctly.
1. Update the brew formula.  Check out the cloudfoundry homebrew tap at https://github.com/cloudfoundry/homebrew-tap, and modify the link to the CLI in the cf-cli formula, bump the version number, and update the SHA1 with the SHA1 of the latest tarball.
1. Update the [plugin-example](https://github.com/cloudfoundry/cli/tree/master/plugin_examples) README.md and CHANGELOG.md with the latest plugin changes