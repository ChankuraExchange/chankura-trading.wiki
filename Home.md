bot is a very low latency cryptocurrency market making trading bot with a full featured web client, backtester, and supports direct connectivity to several cryptocoin exchanges. On modern hardware, it can react to market data by placing and canceling orders in under a millisecond.

![](https://raw.githubusercontent.com/michaelgrosner/tribeca/master/docs/web_ui_preview.png)

Runs on the latest node.js (v7.8 or greater). Persistence is acheived using mongodb. Installation is recommended via Docker, but manual installation is also supported.

Docker compose installation
Install docker compose.

Change the environment variables of env file to match your desired configuration. Input your exchange connectivity information, account information, and mongoDB credentials.

Run docker-compose up -d --build. If you run docker-compose ps, you should see the containers running.

Docker Installation
Please install docker for your system before preceeding. Requires at least Docker 1.7.1. Mac/Windows only: Ensure boot2docker or docker-machine is set up, depending on Docker version. See the docs for more help.

Set up mongodb. If you do not have a mongodb instance already running: docker run -p 27017:27017 --name bot-mongo -d mongo.

Change the environment variables of env file to match your desired configuration. Input your exchange connectivity information, account information, and mongoDB credentials.

Save the Dockerfile, preferably in a secure location and in an empty directory. Build the image from the Dockerfile docker build -t bot .

Run the container docker run -p 3000:3000 --link tribeca-mongo:mongo --env-file ./env --name tribeca -d tribeca. If you run docker ps, you should see tribeca and mongo containers running.

Manual Installation
Ensure your target machine has node v7.8 (or greater) and mongoDB v3 or greater. Also, ensure Typescript 2.2, grunt, and, optionally, forever are installed (npm install -g grunt-cli typescript forever).

Clone the repository.

In the cloned repository directory, run npm install to pull in all dependencies.

Compile typescript to javascript via grunt compile.

cd to the outputted JS files, in tribeca/service.

Create a tribeca.json file based off the provided sample-dev-tribeca.json or sample-prod-tribeca.json files and save it in the current directory. Modify the config keys (see configuration section) and point the instance towards the running mongoDB instance.

Set environmental variable TRIBECA_CONFIG_FILE to full path of tribeca.json

Run forever start main.js to start the app.

# Configuration
# EXCHANGE

Chankura REST API only. Ensure the Chankura-specific properties have been filled out. REST API is not suitable to millisecond latency trading. Production environment only.

null - Test in-memory exchange. No exchange-specific config needed.

BOT_MODE

prod

dev

MongoDbUrl - If you are on OS X, change "tribeca-mongo" in the URL to the output of boot2docker ip on your host machine. If you are running an existing mongoDB instance, replace the URL with the existing instance's URL. If you are running from a Linux machine and set up mongo in step 1, you should not have to modify anything.

ShowAllOrders - Show all orders sent from the application in the Orders List in the UI. This is useful for debugging/testing, but can really negatively impact performance during real trading.

TradedPair - Any combination of the following currencies are supported, if the target EXCHANGE supports trading the currency pair:

ZAR
BTC
LTC
EUR
GBP
CNY
ETH
BFX
RRT
ZEC
BCN
DASH
DOGE
DSH
EMC
FCN
LSK
NXT
QCN
SDB
SCB
STEEM
XDN
XEM
XMR
ARDR
WAVES
BTU
MAID
AMP
WebClientUsername and WebClientPassword - Username and password for web UI access. If kept as NULL, no the web client will not require authentication (Not recommended at all!!)

Input your exchange connectivity information, account information, and API keys in the config properties for the exchange you intend on trading on.

Application Usage
Open your web browser to connect to port 3000 of the machine running bot. If you're running bot locally on Mac/Windows on Docker, replace "localhost" with the address returned by boot2docker ip.

Read up on how to use bot and market making in the wiki.

Set up trading parameters to your liking in the web UI. Click the "BTC/USD" button so it is green to start making markets.

# Web UI
Once bot is up and running, visit port 3000 of the machine on which it is running to view the admin view. There are inputs for quoting parameters, grids to display market orders, market trades, your trades, your order history, your positions, and a big button with the currency pair you are trading. When you're ready, click that button green to begin sending out quotes. The UI uses a healthy mixture of socket.io and angularjs.

# REST API
Bot also exposes a REST API of all it's data. It's all the same data you would get via the Web UI, just a bit easier to connect up to via other applications. Visit http://localhost:3000/data/md for the current market data, for instance.