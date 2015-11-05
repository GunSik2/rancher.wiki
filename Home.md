## Sub projects ##
- [Rancher](https://github.com/rancher/rancher) is a complete platform for operating Docker in production.
- [RancherOS](https://github.com/rancher/os) is a 20mb Linux distro that runs the entire OS as Docker containers
- [Convoy](https://github.com/rancher/convoy) is Docker storage driver for backup and recovery of Docker volumes

## Rancher ##
Launching management server with Vagrant
```
git clone https://github.com/rancher/rancher
vagrant up
```
Launching management server manually
```
docker run -d --restart=always -p 8080:8080 rancher/server
```
Add Hosts
```
```

## RancherOS ##
Running RancherOS 
```bash
git clone https://github.com/rancher/os-vagrant
cd os-vagrant
vagrant up
vagrant ssh
```

Upgrade
```bash
docker ps
sudo system-docker ps
sudo ranchectl -v
sudo ranchectl os list
sudo ranchectl os upgrade
```

Downgrade
```bash
sudo ranchectl -v
sudo ranchectl os list
sudo ranchectl os upgrade -i rancher/os:v0.7.0
```

## Convoy ##
Backup
```
sudo docker run -it -v vol1:/vol1 --volume-driver=convoy ubuntu
# touch /vol1/foo
# exit
sudo convoy snapshot create vol1 --name snap1
sudo convoy backup create snap1 --dest s3://convoy-demo@us-west-2/
```
Restore
```
sudo convoy create vol1 --backup s3://convoy-demo@us-west-2/?backup=7a07c344-...-2898604baad3
sudo docker run -it -v vol1:/vol1 --volume-driver=convoy ubuntu
# ls /vol1/foo
```