## How to run go-shadowsocks2 server as systemd unit

```
wget https://raw.githubusercontent.com/dfang/go-shadowsocks2/develop/examples/systemd.example -O go-shadowsocks2.service

***** edit as you want ****

mv go-shadowsocks2.service /etc/systemd/system/go-shadowsocks2.service

sudo systemctl daemon-reload

sudo systemctl enable go-shadowsocks2
sudo systemctl start go-shadowsocks2
sudo systemctl status go-shadowsocks2
```
https://github.com/shadowsocks/go-shadowsocks2/issues/15
