Lab 01: Linux User Account Lifecycle

Goal: Practice the help desk basics of creating, locking, unlocking, disabling, and restoring a user account, with proof at each step.

Setup: Ubuntu VM in VirtualBox on a Windows host (4GB RAM, 2 CPUs, 50GB disk), reset from a "Fresh install" snapshot.

Steps
Check the starting state. id testuser returned "no such user," so the account didn't exist.

Create the user. sudo adduser testuser, set a password, and skipped the optional contact fields.

<img width="1920" height="923" alt="VirtualBox_Ubuntu-lab-01_16_12_2026_17_13_03" src="https://github.com/user-attachments/assets/86c02df9-de07-4c5d-8b6c-8e41557f2fd0" />



Verify it. id testuser now showed the user.

Baseline login. su testuser with the password worked, and exit returned me to my account.

Lock it. My first try used --lock-style wording without the right dashes and printed the usage list. The working command was sudo passwd -l testuser.
<img width="1920" height="923" alt="VirtualBox_Ubuntu-lab-01_16_12_2026_17_13_46" src="https://github.com/user-attachments/assets/39a59723-8d33-4ee1-a7e9-0d5c9e082a1b" />
<img width="1920" height="923" alt="VirtualBox_Ubuntu-lab-01_16_12_2026_17_14_03" src="https://github.com/user-attachments/assets/c7436bbf-a9c9-4a90-b474-18277132ec57" />


Check the status. sudo passwd -S testuser showed L (locked). My first attempt had a typo, so it errored until I fixed it.

Prove the lock. su testuser gave an authentication failure.
Unlock it. sudo passwd -u testuser, then sudo passwd -S testuser showed P (usable password).

Prove the unlock. I first typed the password on the command line and got "permission denied." Running su testuser alone and entering the password at the prompt worked, and exit returned me.

Disable login with a shell swap. usermod -s to nologin printed a "missing or non-executable shell" warning.

Troubleshoot. grep testuser /etc/passwd looked right, but su testuser said "failed to execute /usr/sbin/nologin: no such file or directory." So the stored path was wrong, even though I couldn't spot the typo.

Fix. which nologin printed the real path, and sudo usermod -s $(which nologin) testuser let the shell fill it in exactly.

Prove it. su testuser accepted the password, then said "This account is currently not available."

Restore. sudo usermod -s /bin/bash testuser, then su testuser worked again.
<img width="1920" height="923" alt="VirtualBox_Ubuntu-lab-01_16_12_2026_17_14_13" src="https://github.com/user-attachments/assets/2e76b7a2-2ee2-42bd-9101-d7780e5d767a" />

Key takeaways
passwd -l only blocks password logins. Other methods, like SSH keys, can still work.

Locking gives an authentication failure. Swapping to nologin accepts the password but refuses the session.

Options are case sensitive: passwd -S is status.

Success from usermod prints nothing, and the username goes last.

Let the system supply paths ($(which nologin)) instead of typing them.

Mistakes and fixes
Wrong option format for the lock, which printed the usage list.
Typed the password on the su command line.
Bad shell path, found with su and fixed with which.

*used an AI assistant for stumps and notes help, i ran every command myself and researched inner tools in 'man' pages.*
