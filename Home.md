Welcome to the bfx-hf-node wiki!

How to use:

1. Make sure you have linux host with public IP assigned. Best option, in the cloud to have better connectivity. I use DigitalOcean.

2. Linux host should have Docker 18.xx and Docker Compose installed. DigitalOcean provides ready to use latest Ubuntu with latest Docker with one click.

3. Once host is ready:
- `git clone https://github.com/nomad-cr/bfx-hf-node.git`
- `git checkout tags/v1.0.4`
- `cd bfx-hf-node`

4. Create and start containers:

`bfx-hf-node` uses the following environment variables:
- `API_KEY` - API Key from Bitfinex/Ethfinex
- `API_SECRET` - API Secret from Bitfinex/Ethfinex
- `WS_URL` - Default is `wss://api.bitfinex.com/ws/2`. For Ethfinex should be explicitly specified.
- `REST_URL` - Default is `https://api.bitfinex.com`. For Ethfinex should be explicitly specified.

Easiest way to run with single command like following:
```
API_KEY=change-me API_SECRET=change-me docker-compose up -d
```

This will pull necessary containers, create them and start them.

Then to stop everything:

```
docker-compose down
```