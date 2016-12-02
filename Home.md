Make sure these tools are installed and running the versions specified in the
repo's
[README](https://github.com/kalamuna/drupal-vm#1---install-vagrant-and-virtualbox):

1.  **VirtualBox** ([download](https://www.virtualbox.org/wiki/Downloads))

1.  **Vagrant** ([download](https://www.vagrantup.com/downloads.html))

1.  **Vagrant Host Manager**, a Vagrant plugin that automatically updates your
    `/etc/hosts` file with the local site domains. Make sure Vagrant is
    installed first, then paste this command into Terminal and hit enter:

    ```
    vagrant plugin install vagrant-hostmanager
    ```
    _This step may not work on Linux. It's okay to skip, just don't forget to
    manually add your sites to `/etc/hosts` later._

1.  [**Vagrant Manager**](http://vagrantmanager.com/) (OS X only, optional), a
    handy little Menu Bar tool for controlling the virtual machine.

1.  **Ansible**. To install, I recommend using [Homebrew](http://brew.sh/) (or
    your equivalent \*nix package manager), but the [Ansible
    docs](http://docs.ansible.com/ansible/intro_installation.html) provide
    other options (source, pip, etcetera).

    To install Homebrew (OS X only), copy/paste the following command into
    Terminal and hit enter:
    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
    And then to install Ansible, use your package manager:
    ```
    brew install ansible
    ```

--

Now proceed to [[Installation|1.-Installation]] »
