Instructions may vary depending on the Docker host's operating system. The following are for Debian / Kali

```sh
# Add GPG keys
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

# Add source repo
echo 'deb https://download.docker.com/linux/debian stretch stable' > /etc/apt/sources.list.d/docker.list
apt-get update && apt-get install docker-ce

# Enable at boot, if you like
systemctl start docker
```