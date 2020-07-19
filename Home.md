# Getting Started With erpnext-docker-debian

There are 3 way to use [erpnext-docker-debian image](https://hub.docker.com/r/pipech/erpnext-docker-debian/).

1. [Trial setup](https://github.com/pipech/erpnext-docker-debian/wiki/Trial-Setup) This setup is the most easy and straightforward way to run ERPNext on Docker, it will run pre-build docker image from Docker hub.

1. [Development Setup - Inside Container](https://github.com/pipech/erpnext-docker-debian/wiki/Development-setup-Inside-Container-with-VS-Code) This will setup develop environment inside container.

1. [Development Setup (Depreciated)](https://github.com/pipech/erpnext-docker-debian/wiki/Development-Setup-(Depreciated)) This setup will share apps and sites folder to host machine so you could explore the code.

1. [Production setup](https://github.com/pipech/erpnext-docker-debian/wiki/Production-Setup) In this setup we use the same ERPNext image as we use in trial setup and config it to run production and instead of running all service in single container we separate some and put it into 8 container, and most important thing is it separate data volumes from container to docker volumes.

In any command if there is `<something>` that means it just a name or container id you should change it to suit your environment.

Example :

Change this > `docker run -it -p 8000:8000 -p 9000:9000 --name <container_name> pipech/erpnext-docker-debian:mas-py3-latest bash`

To this > `docker run -it -p 8000:8000 -p 9000:9000 --name anything pipech/erpnext-docker-debian:mas-py3-latest bash`

**Requirements**
* [Docker](https://docs.docker.com/get-started/#conclusion-of-part-one)
* [Git](https://git-scm.com/download/linux)

## Image Tags
1. **v10.x.x (v10) - v10 [python2]**
  * v10-py2-latest
2. **Master (mas) - v11 [python2, python3]**
  * mas-py2-latest
  * mas-py3-latest
3. **Develop (dev) - v12 [python3]**
  * dev-py3-latest


## Usage on AWS EC2
Guide to setup EC2 instance for running erpnext-docker-debian image.

* [Setup AWS EC2](https://github.com/pipech/erpnext-docker-debian/wiki/Setup-Amazon-EC2)
* [Setup Node Exporter on AWS EC2](https://github.com/pipech/erpnext-docker-debian/wiki/Setup-Node-Exporter-on-AWS-EC2)
* [Backup AWS EC2 to AMI](https://github.com/pipech/aws-lambda-ami-backup)
