# OWASP Web Testing Lab

docker run -d -p 127.0.0.1:3000:3000 --name juice-shop bkimminich/juice-shop
Unable to find image 'bkimminich/juice-shop:latest' locally
latest: Pulling from bkimminich/juice-shop
47022ed985f7: Pull complete 
c172f21841df: Pull complete 
fc4330146a1c: Pull complete 
777e9d0975e4: Pull complete 
d6b1b89eccac: Pull complete 
2780920e5dbf: Pull complete 
7c12895b777b: Pull complete 
3214acf345c0: Pull complete 
52630fc75a18: Pull complete 
dd64bf2dd177: Pull complete 
b839dfae01f6: Pull complete 
c3c9c2f21e6c: Pull complete 
ec1b04bf2eb2: Pull complete 
388a4a825d2d: Pull complete 
dc3a277fba81: Pull complete 
7c99b5774dc0: Pull complete 
208bf18bfcdc: Pull complete 
dd0d9bfd3bee: Pull complete 
7cc70dfd88cf: Pull complete 
8224d91da70b: Pull complete 
1a4be5562d92: Pull complete 
5ee374683836: Pull complete 
49f758a30c29: Pull complete 
223c81e4adf5: Pull complete 
Digest: sha256:c8288fd89be5f223479806211603c3de10c62fc650bba101772f2aef5abeef0d
Status: Downloaded newer image for bkimminich/juice-shop:latest
b8aef4cebdb5c7c393a2f16a0c633b7b3dda12d4d5424869537c341e4e7b033c

whatweb --max-redirects 2 --no-errors "http://localhost:3000"
Output is Screenshot 2026-12-28 171245.png

nmap -sV -sC -p 3000,8080,4280 localhost
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 17:16 +0530
Warning: Hostname localhost resolves to 2 IPs. Using 127.0.0.1.
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000055s latency).
Other addresses for localhost (not scanned): ::1

PORT     STATE  SERVICE        VERSION
3000/tcp open   ppp?
4280/tcp closed vrml-multi-use
8080/tcp closed http-proxy

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.04 seconds

curl -fsSL https://download.docker.com/linux/debian/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

cd /etc/apt/keyrings 
ls
docker.gpg

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
Get:1 https://download.docker.com/linux/debian trixie InRelease [32.5 kB]
Get:2 https://download.docker.com/linux/debian trixie/stable amd64 Packages [56.2 kB]
Get:3 https://download.docker.com/linux/debian trixie/stable amd64 Contents (deb) [2,457 B]
Hit:4 http://http.kali.org/kali kali-rolling InRelease          
Fetched 91.1 kB in 1s (159 kB/s)
2474 packages can be upgraded. Run 'apt list --upgradable' to see them.
The following packages were automatically installed and are no longer required:
  chromium-sandbox  firmware-marvell-prestera  libcompel1         python3-protobuf  python3.13-dev  rpcsvc-proto
  criu              iucode-tool                libpython3.13-dev  python3-pycriu    python3.13-tk   tini-static
Use 'sudo apt autoremove' to remove them.

Installing:
  containerd.io  docker-ce  docker-ce-cli

Installing dependencies:
  docker-buildx-plugin  docker-ce-rootless-extras  docker-compose-plugin  pigz

Suggested packages:
  cgroupfs-mount  | cgroup-lite  docker-model-plugin

REMOVING:
  containerd  docker-buildx  docker-cli  docker.io  runc

Summary:
  Upgrading: 0, Installing: 7, Removing: 5, Not Upgrading: 2474
  Download size: 94.3 MB
  Space needed: 50.3 MB / 79.9 GB available

Get:1 https://download.docker.com/linux/debian trixie/stable amd64 containerd.io amd64 2.4.3-1~debian.13~trixie [23.3 MB]
Get:2 http://mirrors.esto.network/kali kali-rolling/main amd64 pigz amd64 2.8-2 [44.2 kB]
Get:3 https://download.docker.com/linux/debian trixie/stable amd64 docker-ce-cli amd64 5:29.10.2-1~debian.13~trixie [8,623 kB]                                         
Get:4 https://download.docker.com/linux/debian trixie/stable amd64 docker-ce amd64 5:29.10.2-1~debian.13~trixie [25.0 MB]                                              
Get:5 https://download.docker.com/linux/debian trixie/stable amd64 docker-buildx-plugin amd64 0.39.1-1~debian.13~trixie [18.0 MB]                                      
Get:6 https://download.docker.com/linux/debian trixie/stable amd64 docker-ce-rootless-extras amd64 5:29.10.2-1~debian.13~trixie [10.8 MB]                              
Get:7 https://download.docker.com/linux/debian trixie/stable amd64 docker-compose-plugin amd64 5.8.1-1~debian.13~trixie [8,497 kB]                                     
Fetched 94.3 MB in 42s (2,240 kB/s)                                                                                                                                    
(Reading database… 624353 files and directories currently installed.)
Removing docker.io (28.5.2+dfsg4-5)…
'/usr/share/docker.io/contrib/nuke-graph-directory.sh' -> '/var/lib/docker/nuke-graph-directory.sh'
Removing containerd (2.1.9+ds1-5)…
Removing docker-buildx (0.29.1+ds1-4)…
Removing docker-cli (28.5.2+dfsg4-5)…
Removing runc (1.3.6+ds1-1)…
Selecting previously unselected package containerd.io.
(Reading database… 623988 files and directories currently installed.)
Preparing to unpack …/0-containerd.io_2.4.3-1~debian.13~trixie_amd64.deb…
Unpacking containerd.io (2.4.3-1~debian.13~trixie)…
Selecting previously unselected package docker-ce-cli.
Preparing to unpack …/1-docker-ce-cli_5%3a29.10.2-1~debian.13~trixie_amd64.deb…
Unpacking docker-ce-cli (5:29.10.2-1~debian.13~trixie)…
Selecting previously unselected package docker-ce.
Preparing to unpack …/2-docker-ce_5%3a29.10.2-1~debian.13~trixie_amd64.deb…
Unpacking docker-ce (5:29.10.2-1~debian.13~trixie)…
Selecting previously unselected package pigz.
Preparing to unpack …/3-pigz_2.8-2_amd64.deb…
Unpacking pigz (2.8-2)…
Selecting previously unselected package docker-buildx-plugin.
Preparing to unpack …/4-docker-buildx-plugin_0.39.1-1~debian.13~trixie_amd64.deb…
Unpacking docker-buildx-plugin (0.39.1-1~debian.13~trixie)…
Selecting previously unselected package docker-ce-rootless-extras.
Preparing to unpack …/5-docker-ce-rootless-extras_5%3a29.10.2-1~debian.13~trixie_amd64.deb…
Unpacking docker-ce-rootless-extras (5:29.10.2-1~debian.13~trixie)…
Selecting previously unselected package docker-compose-plugin.
Preparing to unpack …/6-docker-compose-plugin_5.8.1-1~debian.13~trixie_amd64.deb…
Unpacking docker-compose-plugin (5.8.1-1~debian.13~trixie)…
Setting up docker-buildx-plugin (0.39.1-1~debian.13~trixie)…
Setting up containerd.io (2.4.3-1~debian.13~trixie)…
Installing new version of config file /etc/containerd/config.toml…
containerd.service is a disabled or a static unit, not starting it.
Setting up docker-compose-plugin (5.8.1-1~debian.13~trixie)…
Setting up docker-ce-cli (5:29.10.2-1~debian.13~trixie)…
Setting up pigz (2.8-2)…
Setting up docker-ce-rootless-extras (5:29.10.2-1~debian.13~trixie)…
Setting up docker-ce (5:29.10.2-1~debian.13~trixie)…
Installing new version of config file /etc/default/docker…
Installing new version of config file /etc/init.d/docker…
Processing triggers for man-db (2.13.1-1)…
Processing triggers for kali-menu (2026.2.6)…

sudo systemctl enable docker --now

sudo docker run hello-world

sudo usermod -aG docker $USER
newgrp docker

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

