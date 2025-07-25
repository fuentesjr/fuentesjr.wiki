# ⛰️ Overview
<img width="128" height="86" alt="Oracle-Cloud" src="https://github.com/user-attachments/assets/107ff751-0c65-4c34-8978-38834097555a" />
This page documents the process for deploying a Rails application (via Kamal) to Oracle Cloud. Specifically it covers utilizing Kamal to deploy to OCI (Oracle Cloud Infrastructure) compute instances.

# Kamal Configuration
## Update `config/deplo.yml`
We'll want to update:
1. image (Name of container image)
2. servers (The servers we'll be deploying to
3. proxy (our applications dns record)
4. registry (the docker image registry we'll be using ... e.g. [ghcr.io](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry))
5. ssh/user (the user used to ssh into servers ... i.e. `opc`)

## Preparing the VM for Kamal
As mentioned on the Kamal [docs page](https://kamal-deploy.org/docs/configuration/ssh/):

>If you are using a non-root user, you may need to bootstrap your servers manually before using them with Kamal

OCI doesn't give you the `root` user. Instead, you will get a user named `opc` with sudo access, so we'll need to do this by manually ssh'ing into the VM (i.e. `ssh opc@ip`):


Install official docker repo
```
sudo dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
```

Install docker engine
```
sudo dnf install docker-ce docker-ce-cli containerd.io
```

Enable and start docker service
```
sudo systemctl enable docker
sudo systemctl start docker
```

Confirm installation
```
sudo docker run hello-world
```

Run docker without sudo
```
sudo usermod -aG docker opc
```
