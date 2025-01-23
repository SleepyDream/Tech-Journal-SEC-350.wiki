* Rsyslog doesn't give timezone in the logs, which can cause havoc across timezones
* Thankfully, its easy to fix
* For Ubuntu, in /etc/rsyslog.conf there is a variable called `ActionFileDefaultTemplate` that can be commented out to enable precision timestamps
* But in CentOS and similar variants, the variable is commented as `Use default timestamp format`
* Comment it out
* But for log01 it is still `ActionFileDefaultTemplate`? Weird, but workable