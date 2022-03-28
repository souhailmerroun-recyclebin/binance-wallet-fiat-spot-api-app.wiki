## Development

`docker run --rm -v $(pwd):/app composer --ignore-platform-reqs --no-scripts install`

`./vendor/bin/sail up`

## Production

You can deploy to Heroku with 1 click. 

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/cryptoyell/binance-wallet-fiat-spot-api/tree/v0.1.2)