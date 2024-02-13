#  Docker Lab Setup Guide

The Docker lab focused on containerization using Docker on an Ubuntu 20.04 cloud server. The lab involved configuring network settings, installing Docker, running Docker containers, and deploying a WordPress instance using Docker Compose.
## 1. Configure system
[00-installer-config.yaml](https://github.com/tmansfield42/Tech-Journal/commit/40ea61cb78f11a78b7a76f7eb4b99d45eac6f530)

## 2. Install Docker

```sudo apt update``` 

```sudo apt install apt-transport-https ca-certificates curl software-properties-common ``` 

```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - ``` 

```sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" ``` 

```sudo apt install docker-ce``` 

```sudo usermod -aG docker michael``` 

```sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose``` 

```sudo chmod +x /usr/local/bin/docker-compose``` 

# 3. Configure Docker

```mkdir ~/wrdpress``` 

```cd ~/wrdpress``` 

```nano index.html``` 

[index.html](https://github.com/tmansfield42/Tech-Journal/blob/main/wrdpressindex.html)

```nano docker-compose.yml``` 

[docker-compose.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/docker-compose)


4. Set Up Networking
You’ll also need to set up networking for your Docker containers. [This can be done using Docker’s built-in networking features](https://docs.docker.com/get-started/)[1](https://docs.docker.com/get-started/).

5. Create a Dockerfile
[A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image](https://docs.docker.com/get-started/)[1](https://docs.docker.com/get-started/).

6. Build and Run Docker Containers
[With your Dockerfile, you can then build your Docker image and run it as a container](https://docs.docker.com/get-started/)[1](https://docs.docker.com/get-started/).

7. Docker Commands
[Familiarize yourself with common Docker commands such as docker pull, docker run, and docker ps](https://docs.docker.com/get-started/)[1](https://docs.docker.com/get-started/).

8. Set Up Jupyter Notebook Server
[If you’re planning to do data science work, you might want to set up a Jupyter Notebook server using Docker](https://www.dataquest.io/blog/docker-data-science/)[3](https://www.dataquest.io/blog/docker-data-science/).

9. Understand Sudo Users
[In Ubuntu, users are added to the sudo group, while in CentOS, users are added to the wheel group](https://i12bretro.github.io/tutorials/0467.html)[4](https://i12bretro.github.io/tutorials/0467.html).