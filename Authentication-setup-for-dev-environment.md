## Instructions

(borrowed from https://github.com/avalonmediasystem/avalon-docker/blob/development/networking.md)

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