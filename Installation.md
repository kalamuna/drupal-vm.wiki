1.  Clone this GitHub repository via your `git` tool of choice or the command
    line. I recommend putting it in your home directory, at `~/.drupalvm`:

    ```
    git clone git@github.com:kalamuna/drupal-vm.git ~/.drupalvm
    ```
    Note that prefixing a folder with dot (`.`) makes it invisible to OS X
    Finder. To navigate to the folder in Finder, choose "Go to Folder" from the
    "Go" menu (or press `CMD+SHIFT+G`) and enter `~/.drupalvm`

    ![Screenshot of "Go to Folder" menu item](http://i.imgur.com/2d3nCxU.png)

1.  Inside the root of the Drupal VM folder, open `local.config.yml` and adjust
    your VM's memory allocation to be ¼ your total system memory, in megabytes.
    E.g., if my system had 16 GB of memory, I would use `8192` (`4096` for 8
    GB, `2048` for 4 GB, and `1024` for 2 GB).

    _Where to find your total system memory in OS X:_

    ![Screenshot of mac
    settings](http://i.imgur.com/4Ilssk6.png)

    Do not increase the number of CPUs used by the VM, as tests with the latest
    build of VirtualBox show that 1 CPU offers better performance than multiple
    CPUs.

1.  From terminal, `cd` into the Drupal VM folder and run `vagrant
    up`. It may ask you to enter your password at some point. The first `up`
    for a new instance of Drupal VM takes 15-30 minutes (depending on your
    internet connection), and if this is your first time installing Drupal VM
    on this computer altogether, expect another 15-30 minutes while the "base
    box" (pre-configured virtual machine) downloads.
    ```
    cd ~/.drupalvm
    vagrant up
    ```
    You'll need to re-`up` (boot) the virtual machine whenever your computer
    restarts, or after it gets low on battery - virtual machines automatically
    go to sleep when the host (your computer) has low battery. You can do this
    from the [Vagrant Manager](http://vagrantmanager.com/) menu bar tool or
    from terminal (`vagrant up`), and it should only take a few seconds from
    here on out.

1.  Once `vagrant up` is done, visit the [Drupal VM
    dasbhoard](http://dashboard.dvm) in your browser to verify installation.
    You should see a list of sites with their drush aliases and other
    information.  If you don't, it's time to troubleshoot! Start by making sure
    you have the latest versions of Vagrant, VirtualBox, and Ansible installed.
    Open terminal, `cd` to the Drupal VM folder, and run
    `vagrant destroy`. Now, and go back to step 1 and try the installation
    again ;) 

1.  If you installed the Vagrant Host Manager plugin above, you can move right
    along. If you _didn't_ install it, now's the time to update your
    `/etc/hosts` file. Copy the entries provided by the [Drupal VM
    dasbhoard](http://dashboard.dvm) and paste them into your `/etc/hosts`
    file.
