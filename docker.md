## Docker Image Creation
* `apt-get update`
* `apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common vim git iptables iputils-ping net-tools tshark -y`
* `curl -sL 'https://getenvoy.io/gpg' | apt-key add -`
* `apt-key fingerprint 6FF974DB | grep "5270 CEAC"`
* `add-apt-repository "deb [arch=amd64] https://dl.bintray.com/tetrate/getenvoy-deb $(lsb_release -cs) stable"`
* `apt-get update`
* `apt-get install getenvoy-envoy -y`
* `cd ~`
* `git clone https://github.com/daltonhahn/anvil.git`
* `curl -L -o go1.16.linux-amd64.tar.gz https://golang.org/dl/go1.16.linux-amd64.tar.gz`
* `tar -C /usr/local -xzf go1.16.linux-amd64.tar.gz`
* `export PATH=$PATH:/usr/local/go/bin`
* `rm go1.16.linux-amd64.tar.gz`
#### Docker Image <anvil:init>
---
* `apt-get update`
* `apt-get install netcat dnsutils`
* `cd ~/anvil`
* `export PATH=$PATH:/usr/local/go/bin`
* `go build -o bin/anvil main.go`
#### Docker Image <anvil:presec>


## Dev Environment
* Create dedicated network for containers
  * `docker network create <net_name>`
* Create two containers with unique hostnames and attach to network
  * `docker run --privileged --hostname <unique_hostname> -it --network=<net_name> <container_image>`
    * Must run in privileged mode in order to correctly use iptables
