1.  _Help! My drush is broken! I just `destroy`ed and re-`up`ed my Drupal VM,
    and now I can't import databases._

    If you see this message:
    ```
    Warning: Remote host identification has changed
    ```
    then you need to clean up `~/.ssh/known_hosts`. You can either delete that
    file entirely or open it up in a text editor and delete every line with
    `.dvm` in it and the line with `192.168.88.88` in it.

1.  _Gosh, wouldn't it be nice to be able to browse my Drupal VM databases with a GUI?_

    Yup! It sure would be, and today's your lucky day: Drupal VM comes with
    [Adminer](http://adminer.dvm?username=root) built-in, or you can use fancy
    native GUIs like [Sequel Pro](https://www.sequelpro.com/). Use the settings
    in the screenshot below, or import them via [this
    plist](https://deraps.s3.amazonaws.com/f/DrupalVM.54713.plist).

    ![Database connection settings](http://i.imgur.com/pCQG9U3.png)

1.  _Why append `_drupalvm` to database names?_

    As a flag to provide peace-of-mind that "Yes, this is my local" when
    running `sql-drop` and other scary operations. E.g., When I see:

    > $ drush @client.dvm sql-drop  
    > ...  
    > Are you sure you want to drop the database
    > <code>mysite_<strong><em>drupalvm</strong></em></code>?

    I can breathe easy seeing `_drupalvm` at the end. And then one day when I
    accidentally use Drush alias
    <code>@client.<strong><em>com</em></strong></code> instead of
    <code>@client.<strong><em>dvm</em></strong></code>, I will see:

    > $ drush @client.com sql-drop  
    > ...  
    > Are you sure you want to drop the database
    > <code>mysite_<strong><em>live</strong></em></code>?

    And hopefully this will cause me to pause for just a moment before pressing
    `y`.

1.  _Can I add some local sites without committing them to this repo?_

    Yes, see [[Care and Feeding|Care-and-Feeding]].
