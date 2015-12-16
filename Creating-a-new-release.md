1. Confirm that you have working code. 
1. Tag our code by running the bin/bump-version script. EXAMPLE: `bin/bump-version minor`
1. Update CHANGELOG.md with the release notes. Use, e.g., `bin/generate-changelog v6.2.0 v6.3.0`.
1. Run `bin/commit-version-bump` to add the CHANGELOG to the tagged version bump.
1. Push the bump commit 
1. Push latest tags with `git push --tags`
1. Wait for the build to go green.  If it does, then the "build and release" job should notice the tag and create the appropriate assets in the releases directory on S3.
1. Sign the OSX installer manually:
  * Download the newly-published, unsigned installer from S3 (LastPass: aws ci, S3 bucket: go-cli/$RELEASE_TAG)
  * Get [xar 1.6.1](http://mackyle.github.io/xar/)
  * Follow [these](https://mackyle.github.io/xar/howtosign.html) steps, using the CF Developer ID Installer key (LastPass Secure Note)
  * Verify the new installer is signed correctly: pkgutil --check-signature signed-installer.pkg
  * Replace the unsigned installer on S3 with the new, signed installer
1. Pause 'Build-and-Release' job until the 'release tag` is cleared
1. Update the [CLAW](https://github.com/cloudfoundry/CLAW). Inside the code for claw.rb, add the new version to the list of available versions.  Then, push the new version to github and run.pivotal.io
1. Create the release notes.  There's a script to help you, named 'generate-release-notes', which takes the previous version as an argument.  EXAMPLE: `bin/generate-release-notes v6.2.0`
1. Manually clean up the release notes, and put them in the Github release notes page. Confirm the links to the CLAW work correctly.
1. Update the brew formula.  Check out the pivotal homebrew repo at https://github.com/pivotal/homebrew-tap, and modify the link to the CLI in the CLI formula, bump the version number, and update the SHA1 with the SHA1 of the latest tarball. Then submit this change as a pull request.
1. Update the [plugin-example](https://github.com/cloudfoundry/cli/tree/master/plugin_examples) README.md and CHANGELOG.md with the latest plugin changes