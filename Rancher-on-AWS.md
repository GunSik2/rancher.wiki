
Amazon Linux Image 
Docker
```
sudo yum update -y
sudo yum install -y docker
sudo service docker start
sudo usermod -a -G docker ec2-user
```
Rancher
```
docker run -d --restart=always -p 8080:8080 rancher/server
```
