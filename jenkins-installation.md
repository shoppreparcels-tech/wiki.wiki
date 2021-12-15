step1:  create server & basic installation

step2:  ##Install java
````
 java -version
 sudo yum install java-1.8.0-openjdk.x86_64
 java -version
 sudo yum update
````

step 3:  ###install jenkins
````
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
sudo wget -O /etc/yum.repos.d/jenkins.repo     https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum install jenkins
sudo systemctl start jenkins 
sudo systemctl status jenkins
sudo systemctl daemon-reload
curl http://localhost:8080
````
##Browser  http://ip_address:8080
It will ask secret key, that is stored in server so log in server 

##find password here  ```` sudo nano /var/lib/jenkins/secrets/initialAdminPassword ````
##Copy this password > goto browser paste it

click on Continue

Select install selected plugin

###It will  take time

###now create first admin user

save and continue

start using jenkins

step 4:  nginx forwarding: 

cd /etc/nginx/conf.d/
sudo nano jenkins.homesfy.in.conf
###create entry in cloudflare    jenkins.domain.com >  ip_address
````
server {
  server_name jenkins.domain.com;
  location / {
    proxy_pass http://jenkins.domain.com:8080;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $host;
  }
}
````

sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d jenkins.homesfy.in