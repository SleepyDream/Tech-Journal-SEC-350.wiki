* CHANGE DEFAULT PASSWORDS!
* For VyOS: `set system login user [username] authentication plaintext-password [password]`
* Key-based SSH is useful, so use it for commonly accessed machines, especially from mgmt01
* To start, use `ssh-keygen` to create a keypair. Use a passphrase if desired, but it shouldn't be needed
* From there, use `ssh-copy-id -i ~/.ssh/KEY_NAME USERNAME@IP` to SSH into the desired machine and transfer the key, making it so you do not need a password to access that machine, but only from the origin machine (MAKE THIS MGMT01!)
* To log authentication privilege (authpriv) messages from a client, go to the clients rsyslog config and add a new line with the following:
* `authpriv* @LOG_SERVER_IP`
* Restart rsyslog and it should work
* To send authentication logs on VyOS to the logging server, run this in `configure` mode:
* `set system syslog host LOG_SERVER_IP facility authpriv level info`
* commit and save it, it should start working after this
* Syslog page has been updated with new info  