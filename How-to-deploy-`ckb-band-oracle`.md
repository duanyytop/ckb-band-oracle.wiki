`ckb-band-oracle` is a server with Node.js, so we can use [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) to deploy in a production environment.

## Deploy Workflow

1. A private key is essential whose balance must be enough(Free Testnet CKBytes can be claimed from [Faucet](https://faucet.nervos.org/))
2. Clone `ckb-band-oracle` project to your server
```
$ git clone https://github.com/duanyytop/ckb-band-oracle
$ cd ckb-band-oracle
$ yarn install
``` 
3. Add your private key to `.env` file which can be copied from `.env.example`
4. `yarn start` command will make the development environment work well
5. [PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) can make the production environment work well
```
// For example
pm2 start --name ckb-band-oracle 'yarn start'
```