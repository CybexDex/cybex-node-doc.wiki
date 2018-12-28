# 1. Prepare your witness account
1.1 Generate block signing key pair using "get_dev_key" tool
```Bash
./get_dev_key `cat /dev/urandom | head -100 | md5sum | awk '{print $1}'` `cat /dev/urandom | head -100 | md5sum | awk '{print $1}'`
# get_dev_key can be downloaded from https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/get_dev_key
# for example:
#block signing pubkey  = CYB6G3aAaCDb8XdyhZwgd7erfJsFYFm6j2gPQDfaN9hbWQ857Y4wE
#block signing privkey = 5JNfT6AUXqYobmiN32Exv3PLR5Z5pMDy3rj1gdNNQYdFuFYu1qt
# signing key will be used in step 1.3 and 2.2, please hold them carefully
```
1.2 Update your account to lifetime member
```
open web wallet->account->membership->buy lifetime subscription
```
1.3 Prepare empty_wallet.json file and create witness account using "cli_wallet" tool  
Here is an example of empty_wallet.json of cybex main chain. Set chain_id and ws_server if you connect to other chains.
```Json
{
  "chain_id": "90be01e82b981c8f201c9a78a3d31f655743b29ff3274727b1439b093d04aa23",
  "my_accounts": [],
  "cipher_keys": "",
  "extra_keys": [],
  "pending_account_registrations": [],
  "pending_witness_registrations": [],
  "labeled_keys": [],
  "blind_receipts": [],
  "ws_server": "wss://shanghai.51nebula.com",
  "ws_user": "",
  "ws_password": ""
}
```
```Bash
# start cli_wallet and set password
# cli_wallet can be downloaded from https://github.com/CybexDEX/how-to-run-cybex-node/raw/master/bin/cli_wallet
[PROMPT]$ ./cli_wallet -w empty_wallet.json
new >>> set_password 123456
locked >>> unlock 123456
unlocked >>>
# import active private key of you cybex account (notice: active private key can be access from web wallet->account->permissions->active_permissions)
unlocked >>> import_key $ACCOUNT_NAME $ACCOUNT_ACTIVE_PRIV_KEY
# create witness account
unlocked >>> create_witness $ACCOUNT_NAME "$YOUR_URL" true
# update your new witness account with block signing public key(notice: public key is prefixed with CYB)
unlocked >>> update_witness $ACCOUNT_NAME "$YOUR_URL" $BLOCK_SIGNING_PUBKEY true
```
1.4 Collect votes from CYB holders to be a witness account

# 2.Environment Configuration
2.1 Hardware prerequisities
```
* 4 Core CPU or above
* 16G Memory or above
* 500G Storage or above
* 10Mbit/s bandwidth or above
* Linux OS（Ubuntu is recommended）
* Required libraries
  * libcurl
  * libssl
  * openssl
  * libcrypto
```
2.2 Deploy and configuration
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

# query your witness-id
curl --data '{"jsonrpc": "2.0", "method": "lookup_witness_accounts", "params": ["$owner account name", 1], "id": 1}' $FULLNODE_URL
# you will get result in format: 
#{"id":1,"jsonrpc":"2.0","result":[["$YOUR_ACCOUNT_NAME","$YOUR_WITNESS_ID"]]}

# update the config file, input the witness-id and private key(from step 1.1)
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

# 3.Start witness_node and cq
```Bash
export TODAY=`date -u +"%Y%m%d"`

# Start witness_node
${CYBEX_ROOT}/bin/witness_node --data-dir=${CYBEX_ROOT}/data --out-dir=${CYBEX_ROOT}/daily/${TODAY}/wn_out --in-dir=${CYBEX_ROOT}/daily/${TODAY}/wn_in --genesis-json=${CYBEX_ROOT}/genesis.json --plugins "witness"

# Start cq_sync_server
${CYBEX_ROOT}/bin/cq_sync_server ${CYBEX_ROOT}/config/cq/server.xml

# Start cq_sync_client
${CYBEX_ROOT}/bin/cq_sync_client ${CYBEX_ROOT}/config/cq/client.xml
```

# 4.Daily operation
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



# 5.Node upgrade
need to cooperate with community when the chain (node) plans to upgrade.

# 6.Monitoring(optional)
Monitor blockchain
* download zabbix_install.sh
* run zabbix_install.sh

# 7.Maintenance and update
* stop cq and witnessnode 
* update the program
* start cq and witnessnode
* status checking and data checking

# 8.Security(Needed for main chain)
* open 5000 port to all witness node
* open CQ port to ROME Server
* close all other ports

# 9.Cloud Service Recommendation
* Chinese Mainland : Alibaba Cloud
* Other areas: AWS