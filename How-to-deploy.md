`ckb-band-oracle` is a server with Node.js, so [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) can be used to deploy in the production environment.

## Deploy Workflow

1. A private key is essential whose balance must be enough(Free Testnet CKBytes can be claimed from [Faucet](https://faucet.nervos.org/))
2. Clone `ckb-band-oracle` and install dependencies
```
$ git clone https://github.com/duanyytop/ckb-band-oracle
$ cd ckb-band-oracle
$ yarn install
``` 
3. Add your private key to `.env` file which can be copied from `.env.example`
4. Running`yarn start` will make the development environment work well
5. [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) can make the production environment work well
```
// For example
pm2 start --name ckb-band-oracle 'yarn start'
```
> Note: `['BTC', 'ETH', 'DAI', 'REP', 'ZRX', 'BAT', 'KNC', 'LINK', 'COMP', 'BAND']` are the default tokens and any token which is supported by Band protocol can be added to the array in [band.js](https://github.com/duanyytop/ckb-band-oracle/blob/master/src/poster/band.js)

### Deploy Frontent Project `ckb-oracle-bridge`

CKB Oracle Bridge is an oracle bridge fetching the oracle data of Band Protocol from Nervos CKB and displaying oracle data with web pages.

[How to Deploy](https://github.com/duanyytop/ckb-oracle-bridge/wiki/How-to-Deploy) can ensure that the `ckb-oracle-bridge` is deployed and running well.