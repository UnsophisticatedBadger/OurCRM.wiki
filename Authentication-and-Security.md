# Authentication & Security

OurCRM protects your data with a single master password. Everything on this page works fully offline — authentication has no dependency on any external account or integration.

## Create Master Password
The first time you launch OurCRM, you're asked to create a master password before you can do anything else. The password must be at least 12 characters and include an uppercase letter, a lowercase letter, a digit, and a special character; a checklist below the field turns each requirement green as you satisfy it, live as you type. A confirmation field must match before you can continue, and a "Show" toggle lets you check what you've typed without exposing the confirmation field. Only a secure hash of your password is stored, in your operating system's credential store — OurCRM never stores or transmits the plain password. Closing the dialog before finishing exits the app without creating a database.

## Recovery Password
Immediately after you create your master password, OurCRM generates a 32-character recovery password and shows it once, formatted with dashes for readability. Write it down and store it somewhere safe: it's the only way back into your data if you ever forget your master password. You must check both confirmation boxes and type CONFIRM exactly before you can continue, and you can copy the recovery password to your clipboard from this screen. If you close the screen instead of confirming, OurCRM deletes the database and master password it just created and exits — recovery setup must be completed in the same session the master password was created.

## Database Encryption
Every OurCRM database file is encrypted at rest. Even if someone gets hold of your laptop or copies the raw database file off it, the data inside is unreadable without your master password. This is automatic — there's no setting to turn on or configuration to manage. The database is only ever decrypted while you're logged in; it's re-encrypted the moment you log out or close the app.

## Log In and Out
On every launch after the first, OurCRM asks for your master password before showing any data. Enter it correctly and the app opens to your dashboard; get it wrong and OurCRM tells you, with a wait time that doubles after each consecutive failed attempt (2s, then 4s, then 8s, ...) before you can try again. You can log out at any time — via File > Logout or the toolbar logout button — without closing the app. Logging out returns you to the login screen, re-encrypts and closes the database, and makes your data inaccessible until you log back in with the correct password.

## Change Master Password
You can change your master password at any time from Settings → Security by clicking "Change Master Password." You'll be asked for your current password plus a new one and its confirmation; the same live checklist and Show toggle from account creation appear here so you can watch each requirement turn green as you type. An incorrect current password shows an error without closing the dialog. On success, OurCRM re-encrypts your entire database under the new password and logs you out immediately — you must log back in with the new password to continue, which confirms the change took effect. Your old password stops working the moment the change succeeds. If re-encryption fails partway through (for example, the disk runs out of space), your existing database is left untouched and still accessible with the old password — you never end up with a partially re-encrypted, unreadable database.

## Auto-Lock After Inactivity
If you step away from your desk, OurCRM locks itself automatically after a period of inactivity — you don't have to remember to lock it yourself. Any keyboard or mouse input resets the countdown while you're actively working, so normal use never triggers it. The lock screen covers your data completely until you enter your master password again; an incorrect password shows an error without dismissing the lock. Unlocking returns you to exactly where you were.

The timeout defaults to 10 minutes and is configurable from Settings → Security, from "Never" up to 480 minutes (8 hours). Changes take effect immediately, without needing to restart the app.