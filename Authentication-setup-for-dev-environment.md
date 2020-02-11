### Overview
This will allow you to run applications on the designated port (generally 3000 - but 3334 in this example) - and access them at [http://devbox.library.northwestern.edu:3000](http://devbox.library.northwestern.edu:3000). This is necessary for doing things like using WebSSO in our dev environment.


## Instructions

(setup borrowed from https://github.com/avalonmediasystem/avalon-docker/blob/development/networking.md)

Create `/Library/LaunchDaemons/org.donut.lo0.172.16.123.1.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>org.donut.lo0.172.16.123.1</string>
    <key>RunAtLoad</key>
    <true/>
    <key>ProgramArguments</key>
    <array>
      <string>/sbin/ifconfig</string>
      <string>lo0</string>
      <string>alias</string>
      <string>172.16.123.1</string>
    </array>
    <key>StandardErrorPath</key>
    <string>/var/log/loopback-alias.log</string>
    <key>StandardOutPath</key>
    <string>/var/log/loopback-alias.log</string>
  </dict>
</plist>
```

Add to `/etc/hosts`:

```
172.16.123.1    devbox.library.northwestern.edu
```
note: the domain can be anything as long as it ends with `.northwestern.edu`

note2: you may have to update `/etc/pulse-hosts.bak` with the same information if `/etc/hosts` is being overwritten

Create `/etc/pf.anchors/rails80`

```
rdr pass inet proto tcp from any to 172.16.123.1 port 80 -> 127.0.0.1 port 3000
```

Create `/Library/LaunchDaemons/org.donut.pf.rails80.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>org.donut.pf.rails80</string>
  <key>RunAtLoad</key>
  <true/>
  <key>ProgramArguments</key>
  <array>
    <string>pfctl</string>
    <string>-e</string>
    <string>-f</string>
    <string>/etc/pf.anchors/rails80</string>
  </array>
  <key>StandardErrorPath</key>
  <string>/var/log/pf-rails.log</string>
  <key>StandardOutPath</key>
  <string>/var/log/pf-rails.log</string></dict>
</plist>
```

Execute:

```shell
sudo launchctl load /Library/LaunchDaemons/org.donut.lo0.172.16.123.1.plist
sudo launchctl load /Library/LaunchDaemons/org.donut.pf.rails80.plist
```

### Troubleshooting and Repair
- Sometimes after restarting your machine, you may see the app not respond at devbox.library.northwestern.edu. 

Try this first:
```shell
pfctl -F all && pfctl -f /etc/pf.anchors/rails80 && pfctl -s nat
```

If that doesn't work try doing unloading and reloading the plist files:

```shell
sudo launchctl unload /Library/LaunchDaemons/org.donut.lo0.172.16.123.1.plist
sudo launchctl unload /Library/LaunchDaemons/org.donut.pf.rails80.plist
```

then

```shell
sudo launchctl load /Library/LaunchDaemons/org.donut.lo0.172.16.123.1.plist
sudo launchctl load /Library/LaunchDaemons/org.donut.pf.rails80.plist
```

- Sometimes the packet filter gets reset to the defaults and doesn't reload properly.

If everything is set up as above and you're not getting a response, try:

```shell
sudo pfctl -s nat
```

Output should contain:
```shell
rdr pass inet proto tcp from any to 172.16.123.1 port = 80 -> 127.0.0.1 port 3334
```

If it doesn't, try resetting the packet filter:

```shell
sudo -s
launchctl stop org.donut.pf.rails80
launchctl unload /Library/LaunchDaemons/org.donut.pf.rails80.plist
launchctl load /Library/LaunchDaemons/org.donut.pf.rails80.plist
launchctl start org.donut.pf.rails80
exit
```

Then try `sudo pfctl -s nat` again to see if the `172.16.123.1:80 -> 127.0.0.1:3334` filter shows up.