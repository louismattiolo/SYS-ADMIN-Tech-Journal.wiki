

## steps to block root from being accessed from ssh:

    log into user account via ssh
    use the sudo su - command to become root.
    open the editor for a configuration file with this command: vi /etc/ssh/sshd_config
    uncomment "PermitRootLogin yes" by removing the hashtag, then change the yes to no.
    Save the changes and close the file.
    type systemctl restart sshd to start ssh process with the new config changes.

test by creating a new ssh session and try logging directly into root.
