# Setup the development environment

## On Ubuntu 

`curl -O https://hyperledger.github.io/composer/prereqs-ubuntu.sh`

`chmod u+x prereqs-ubuntu.sh`

_Next run the script - as this briefly uses sudo during its execution, you will be prompted for your password._


`./prereqs-ubuntu.sh`


_Instasll Yeoman_

`npm install -g yo`

_Install Composer Client_

`npm install -g composer-cli`

_Install Composer REST server_

`npm install -g composer-rest-server`

_Useful utility for generating application assets:_

`npm install -g generator-hyperledger-composer`

_Install Playground_

`npm install -g composer-playground`

**_Install Hyperledger Fabric_**

`mkdir ~/fabric-tools && cd ~/fabric-tools

curl -O https://raw.githubusercontent.com/hyperledger/composer-tools/master/packages/fabric-dev-servers/fabric-dev-servers.zip
unzip fabric-dev-servers.zip`

`cd ~/fabric-tools
./downloadFabric.sh`

_**Starting and stopping Hyperledger Fabric**_

`    cd ~/fabric-tools

    ./startFabric.sh

    ./createPeerAdminCard.sh`
