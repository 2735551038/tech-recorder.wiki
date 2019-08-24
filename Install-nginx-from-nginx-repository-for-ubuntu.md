1.Download the key used to sign NGINX packages and the repository, and add it to the apt program’s key ring: 
```
  sudo wget https://nginx.org/keys/nginx_signing.key
  sudo apt-key add nginx_signing.key
```
2.Edit the /etc/apt/sources.list file
3.Add these lines sources.list to name the repositories from which the NGINX open source source can be obtained:
```
  deb https://nginx.org/packages/mainline/ubuntu/ <CODENAME> nginx
  deb-src https://nginx.org/packages/mainline/ubuntu/ <CODENAME> nginx
```
The /mainline element in the pathname points to the latest mainline version of NGINX open source; delete it to get the latest stable version

or
```
sudo sh -c "echo 'deb http://nginx.org/packages/mainline/ubuntu/ '$(lsb_release -cs)' nginx' > /etc/apt/sources.list.d/nginx.list"
```

<CODENAME> is the codename of an Ubuntu release
For example, to get the latest mainline package for Ubuntu 14.04 (“trusty”)
For example, to get the latest mainline package for Ubuntu 16.04 (“xenial”)
5.Install NGINX open source:
```
 sudo apt-get remove nginx-common
 sudo apt-get update
 sudo apt-get install nginx
```
6.Start NGINX open source:
```
sudo systemctl start/stop nginx.service

sudo systemctl reload nginx.service
```
7.Verify that NGINX open source is up and running:
```
  curl -I 127.0.0.1
```
8.Enabling and Disabling Nginx Sites
```
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com
```
