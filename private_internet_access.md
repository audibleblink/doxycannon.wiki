```sh
  mkdir VPN; cd VPN
  wget https://www.privateinternetaccess.com/openvpn/openvpn.zip
  unzip openvpn.zip
  find . -name *ovpn | rename 's/ /_/g'
  sed -i 's/pass/pass auth.txt/' *.ovpn
```
