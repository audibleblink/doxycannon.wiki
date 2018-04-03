```sh
# access a running container
##  get a container-name with `docker ps`
docker exec -it <container-name> sh

# From inside the containers

# see what interfaces have started. if tun0 is not listed, there was an error
# starting the VPN connection
ip addr show

# see what ports are bound. 1080 should be on and used by dante
ss -tlpn

# what processes exists. you should see supervisor, openvpn, and dante
ps aux

# Tail the STDOUT of failing programs
supervisorctl tail (openvpn|dante)

# Tail suprvisor error logs
tail /var/log/supervisor
```