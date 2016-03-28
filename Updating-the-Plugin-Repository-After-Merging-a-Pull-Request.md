After merging a Pull Request for an updated plugin, follow these steps to update the [Plugin index](http://plugins.cloudfoundry.org/ui/):

1. Pull the changes to your workstation:

        cd ~/workspace/cli-plugin-repo
        git pull

2. Target PWS and log in with the cf-cli-eng account (in LastPass):

        cf api api.run.pivotal.io
        cf login -u EMAIL -p PASSWORD

3. Do a zero downtime push

        cf zero-downtime-push plugins -f manifest.yml