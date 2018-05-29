First you’ll need to startup in Single-User mode. Start up in Single-User mode(Opens in new window)(Opens in new window)(Opens in new window) by holding Command-S as the computer starts up. You can release these keys when the black screen with white text appears. If you’re using FileVault, release the keys when you see the login window, or if you’re using a firmware password, you must turn off the password before you can start up in Single-User Mode.

JessicaOnce the scrolling text stops, a prompt appears. At the prompt, type each of these commands on a single line as they appear below. Press Return at the end of each line.
````
/sbin/mount -uw /

rm /var/db/.AppleSetupDone
````
reboot

Please make sure that there is no space between / and .AppleSetupDone.

JessicaAfter entering the last command, the Mac restarts and the Setup Assistant appears. Use Setup Assistant to create a new administrator account. You have to use a different name for this account than what is already being used. But once you have created this account, you can log-in under it, and then use it to change the administrative access of your original account. And once you’ve done that, you can delete the old account.