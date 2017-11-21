## Description
- Here lie the doc and installation instruction to get a POC working with chain.com

## Installation Instruction
1- Remove old version of docker
     
    $ sudo apt-get remove docker docker-engine docker.io


2- Install dependency

    $ sudo apt-get update

    $ sudo apt-get install \
        linux-image-extra-$(uname -r) \
        linux-image-extra-virtual

* **Note**: You may get a message of broken package (on linux Mint at least), so install the following package first : `sudo apt-get install linux-image-generic`

3- Install packages to allow apt to use a repository over HTTPS:

    $ sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common


3- Install Docker CE (Community Edition)

    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

    $ sudo add-apt-repository \
        "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
        $(lsb_release -cs) \
        stable"

    $ sudo apt-get update

    $ sudo apt-get install docker-ce

* **Note** : $(lsb_release -cs) return the distribution of your linux.  Linux mint 18.1 will return "serena" but it's not found on docker server.  Replace $(lsb_release -cs) by "xenial" which is Ubuntu 16.04.


## Reference

[Docker CE Installation Instruction](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#uninstall-old-versions)

[Chain Installation Instruction](https://chain.com/docs/1.2/core/get-started/install)