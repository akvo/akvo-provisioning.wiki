# RancherOS/Keycloak notes

## Install Docker, boot2docker and Docker Machine

Make sure you have a recent version of [VirtualBox](https://www.virtualbox.org/) installed, then:

```bash
brew update && brew install docker boot2docker docker-machine
boot2docker init
```

## Create a RancherOS machine

```bash
docker-machine create -d virtualbox --virtualbox-boot2docker-url \
  https://github.com/rancher/os/releases/download/v0.4.0-rc11/rancheros.iso \
  RancherOSMachine
```

## Setup local environment
Point the docker client on your host to the docker daemon running inside the VM:
```bash
eval $(docker-machine env RancherOSMachine)
```

## Pull and run Keycloak

To run the Keycloak container service and have it log to `stdout`, do the following:

```bash
docker pull jboss/keycloak
docker run -p 8080:8080 jboss/keycloak
```
Note that Keycloak takes a little while to "warm up". Make sure that it's running before moving on.

## Connect to Keycloak

In a new terminal window, use the following command to determine the IP address of the Docker machine:

```bash
docker-machine ip RancherOSMachine
```

Open this IP address on port 8080 in your browser. You should see the standard Keycloak welcome page.
