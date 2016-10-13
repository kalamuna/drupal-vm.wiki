## Updating

When we add new sites or make other changes to the Drupal VM configuration,
pull them in via `git`.
```
cd ~/.drupalvm
git fetch
git rebase
```
To make the changes take effect, a call to `vagrant provision` usually does the
trick. For major changes, you may need to `vagrant destroy` your VM and start
over, but this wipes out your databases and takes a long time to rebuild.
Combine the `provision` with a `reload` (reboot) for maximum efficacy:
```
vagrant reload --provision
```

## Adding new sites

If you need a project added to Drupal VM, only two steps are required:

1. Add an entry to the `sites` or `ucsf_multisites` list in `config.yml`
1. Reprovision your VM: `vagrant reload --provision`

Don't forget to submit an issue or PR to this repo
([kalamuna/drupal-vm](https://github.com:kalamuna/drupal-vm.git)) so the code
change becomes permanent.
