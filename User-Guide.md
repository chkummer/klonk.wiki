# User Guide

## Initial Setup
USB-Serial-Driver and Arduino IDE (or Terminal Application) should be installed on your computer. Connect your klonk to your computer using an USB cable. Open your Arduino IDE select the appropriate port and open the 'Serial Monitor' (or open your Terminal Application and connect to the appropriate port). Within the 'Serial Monitor' or 'Terminal' you should see something like this:

    Please enter "go" to init user, password and RFID-tag
    Please enter "go" to init user, password and RFID-tag

It keeps writing this line until you type `go<Enter>`. Now you should see something like this:

    Init sequence started
    =====================
    Please enter new login user: 

Now type in your user name (followed by <Enter>). In our example we use the account (login name) `testusr`. 

    Please enter new password: 

Now type in the password for this account (user name). In our example we use `testpwd`.

    Please enter new password again: 

re-type your password and the system will respond with something like this:

    New password testpwd is saved - please test before use

Now it's time to associate a RFID-Tag...

    Hold your RFID-Tag close to RFID-Receiver for at least one second to register...

Just do what the text tells you to do. The System will respond with something like this:

    Registered TAG: XXXXXXXXX
    Init seq. done - your login user and passwd are set and RFID-TAG is registered.

Now you have completed the initial setup, you may test/use your klonk now.

**Note:** Make sure you use 'Both NL & CR' within your Arduino Serial Monitor!

## Using klonk
_Please add more text here_

## Administering klonk
_Please add more text here_