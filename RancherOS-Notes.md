# RancherOS/Keycloak notes

## Install Docker and Docker Machine

This document assumes that you have a recent version of [VirtualBox](https://www.virtualbox.org/) installed.

```bash
brew install docker docker-machine
```

## Create a RancherOS machine

```bash
docker-machine create -d virtualbox --virtualbox-boot2docker-url \
  https://github.com/rancher/os/releases/download/v0.4.0-rc11/rancheros.iso \
  RancherOSMachine
```

## Setup local environment

```bash
eval $(docker-machine env RancherOSMachine)
```

## Pull and run Keycloak

```bash
docker pull jboss/keycloak
docker run -p 8080:8080 jboss/keycloak
```

## Connect to Keycloak

```bash
docker-machine ip RancherOSMachine
```

This command will return an IP address. Open that IP address on port 8080
in your browser.
