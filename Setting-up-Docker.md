### Install Docker:

The workflow uses docker containers. So, your system must have docker preinstalled to run this app. To install docker, follow the instructions at https://docs.docker.com/engine/installation/linux/ubuntulinux/

### Add the current user to the docker group:

```
sudo usermod -aG docker currentuser
```

logout and log back in

### Change the default docker image installation directory:

If you are planning to create the docker containers locally, you should probably change the default image installation directory to avoid running out of space. The following instructions are based on Ubuntu. 

First stop docker if it is running.

```
sudo service docker stop
```

Then, edit /etc/default/docker, and add the -g option in the OPTIONS variable. For example to make the installation directory in the directory '/rawdata', add the following.

```
DOCKER_OPTS="-g /rawdata/docker"
```

Then restart docker

```
sudo service docker start
```

Now you are all set:)
