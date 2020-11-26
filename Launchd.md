## How to run go-shadowsocks2 client as launchd daemon

```
wget https://raw.githubusercontent.com/dfang/go-shadowsocks2/develop/examples/com.shadowsocks.go-shadowsocks2.plist -O com.shadowsocks.go-shadowsocks2.plist

***** edit as you want ****

mv com.shadowsocks.go-shadowsocks2.plist ~/Library/LaunchAgents/

launchctl load -w ~/Library/LaunchAgents/com.shadowsocks.go-shadowsocks2.plist
```

you may change log path

```
<key>StandardErrorPath</key>
<string>/usr/local/var/log/ss2-local.log</string>
<key>StandardOutPath</key>
<string>/usr/local/var/log/ss2-local.log</string>
<key>WorkingDirectory</key>
<string>/usr/local/var/go-shadowsocks2/</string>
```

```
plutil -lint  ~/Library/LaunchAgents/com.shadowsocks.go-shadowsocks2.plist
launchctl unload com.shadowsocks.go-shadowsocks2.plist
launchctl load -w com.shadowsocks.go-shadowsocks2.plist
launchctl start ~/Library/LaunchAgents/com.shadowsocks.go-shadowsocks2.plist
ps aux | grep go-shadowsocks2
```

#### links

https://www.launchd.info

https://www.monades.dev/scheduling-jobs-with-launchd-and-friends/

https://serverfault.com/questions/111391/use-an-environment-variable-in-a-launchd-script

http://www.dowdandassociates.com/blog/content/howto-set-an-environment-variable-in-mac-os-x-launchd-plist/

