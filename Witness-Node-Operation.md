### Environment Configuration
* 4 Core CPU or above
* 16G Memory or above
* 500G Storage or above
* 10Mbit/s bandwidth or above
* Linux OS（Ubuntu is recommended）
* Base Lib
  * libcurl
  * libssl
  * openssl
  * libcrypto

### Deploy and start configuration
```Bash
# Create running directory
mkdir cybex; cd cybex
export CYBEX_ROOT=`pwd`

# download prebuilt binaries
mkdir bin
wget https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/witness_node -O ${CYBEX_ROOT}/bin/witness_node
wget https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/cq_append_sbe -O ${CYBEX_ROOT}/bin/cq_append_sbe
wget https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/cq_sync_server -O ${CYBEX_ROOT}/bin/cq_sync_server
wget https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/cq_sync_client -O ${CYBEX_ROOT}/bin/cq_sync_client

# download genesis file
wget https://raw.githubusercontent.com/CybexDEX/how-to-run-cybex-node/master/mainchain/genesis.json -O ${CYBEX_ROOT}/genesis.json

# download config files and create directory for data storage
mkdir -p ${CYBEX_ROOT}/data
wget https://raw.githubusercontent.com/CybexDEX/how-to-run-cybex-node/master/mainchain/config.ini -O ${CYBEX_ROOT}/data/config.ini

# update the config file, input the witness-id and private key
# add or uncomment these two lines
# witness-id = "1.6.X"
# private-key = ["your-signing-pubkey-in-base58-format", "your-signing-privkey-in-wif-format"]

# create directory for daily data(need input the info in server.xml and client.xml)
mkdir -p ${CYBEX_ROOT}/daily

# create directory for cq configuration
mkdir -p ${CYBEX_ROOT}/config/cq

# edit ${CYBEX_ROOT}/config/cq/server.xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<config>
    <cq_path>full-path-to-your-daily-dir/${TODAY}/wn_in</cq_path>
    <heartbeat_interval>1000</heartbeat_interval>
    <connection name="name-of-local-endpoint" port="port-of-local-cq-server" passphrase="passphrase-of-local-cq-server"/>
</config>

# edit ${CYBEX_ROOT}/config/cq/client.xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<config>
    <cq_path>full-path-to-your-daily-dir/${TODAY}/wn_out</cq_path>
    <heartbeat_interval>1000</heartbeat_interval>
    <sleep_interval>5</sleep_interval>
    <connection server="ip-of-rte-cq-server" port="port-of-rte-cq-server" passphrase="passphrase-of-rte-cq"/>
</config>

# create the directory by UTC time for temperary CQ data
export TODAY=`date -u +"%Y%m%d"`
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_in
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_out
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_in_temp
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/logs
```

### Start witness_node and cq
```Bash
# Start witness_node
${CYBEX_ROOT}/bin/witness_node --data-dir=${CYBEX_ROOT}/data --out-dir=${CYBEX_ROOT}/daily/${TODAY}/wn_out --in-dir=${CYBEX_ROOT}/daily/${TODAY}/wn_in --genesis-json=${CYBEX_ROOT}/genesis.json --plugins "witness"

# Start cq_sync_server
${CYBEX_ROOT}/bin/cq_sync_server ${CYBEX_ROOT}/config/cq/server.xml

# Start cq_sync_client
${CYBEX_ROOT}/bin/cq_sync_client ${CYBEX_ROOT}/config/cq/client.xml
```

### daily restart operation
cq need to be restarted everyday, and the operation is recommended to be triggered by Crontab.
the operation must be executed after UTC 00:00:00.

script:
```Bash
#!/bin/bash

export CYBEX_ROOT='your path to root dir of witness node'
export YESTERDAY=`date -u -d "24 hours ago" +"%Y%m%d"`
export TODAY=`date -u +"%Y%m%d"`

mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_in
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_out
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/wn_in_temp
mkdir -p ${CYBEX_ROOT}/daily/${TODAY}/logs

${CYBEX_ROOT}/bin/cq_append_sbe ${CYBEX_ROOT}/daily/${YESTERDAY}/wn_in \
script sod ${CYBEX_ROOT}/daily/${TODAY}/wn_in ${CYBEX_ROOT}/daily/${TODAY}/wn_out

sleep 3

ps auxwww | grep `whoami` | egrep "cq_sync_server" | grep -v grep | awk '{print "kill -9 "$2}' | sh
ps auxwww | grep `whoami` | egrep "cq_sync_client" | grep -v grep | awk '{print "kill -9 "$2}' | sh

sleep 10

nohup ${CYBEX_ROOT}/bin/cq_sync_server ${CYBEX_ROOT}/config/cq/server.xml \
>${CYBEX_ROOT}/daily/${TODAY}/logs/cq_sync_server.log 2>&1 &
nohup ${CYBEX_ROOT}/bin/cq_sync_client ${CYBEX_ROOT}/config/cq/client.xml \
>${CYBEX_ROOT}/daily/${TODAY}/logs/cq_sync_client.log 2>&1 &
```



### Node upgrade
need to cooperate with community when the chain (node) plans to upgrade.

### Daily work
Monitor blockchain
* download zabbix_install.sh
* run zabbix_install.sh

### Maintenance and update
* stop cq和witnessnode 
* update the program
* start cq和witnessnode
* status checking and data checking

### Security
* open 5000 port to all witness node
* open CQ port to ROME Server
* close all other ports

### Cloud Service Recommendation
* Chinese Mainland : Alibaba Cloud
* Other areas: AWS