# Installation

## Requirements 

Either: 

 - Node 6.0.0
 - A working Redis
 - A working RabbitMQ

Or:

 - Docker Engine
 - Docker Compose

## Instructions

**Repo**

First clone the repo:

``` sh
git clone git@github.com:ludovic-gonthier/snowshoe.git
```

**NodeJS via NVM**

If you do not have NodeJS installed yet, we recommend you use [Node Version Management](https://github.com/creationix/nvm) :

``` sh
cd snowshoe
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash

## Install the correct node version
nvm install
## Or use the already installed version
nvm use
```

**Dependencies**

Then install the project dependencies:

``` sh
npm install
```

**Project configuration**

Create a [Github application](Github_application)

Set the correct [environment variables](Environment_variables)

Edit the project configuration file to set other configuration like Pull Request polling interval, rabbitmq connection retry...

**Launching application**

First build the client code:
```
npm run build # To build the client code
```

If you have an access to a Redis and a RabbitMQ:
```
npm run worker # Run one instance of a rabbitmq consumer worker
npm run start # Start the application server

```

Else use docker:
```
docker-compose up
```

If you want to use [forever](https://github.com/foreverjs/forever) to launch the app:

```
forever start --uid "snowshoe-worker" -c "./node_modules/babel-cli/bin/babel-node.js" -a worker/index.js
forever start --uid "snowshoe" -c "./node_modules/babel-cli/bin/babel-node.js" -a server/application.js
```

## Development

Snowshoe application uses **docker-compose** to ease development environment.

If you want to easily start an application, simply run the following command:

```
docker-compose up
```

This will launch a redis, a rabbit-mq, a snowshoe worker and the snowshoe application.

Build the client code:

```
npm run build:development # Build and watch the client code
```

Then you can begin to code! 

**RabbitMQ:**

The rabbit-mq is launched with the management plugin already plugged, so you can access the queue dashboards on the URL `http://127.0.0.1:15672`.

The credentials to enter once on the management page are:
- Username: guest
- Password: guest

**Redis:**

To access the redis-cli inside the container, run the following command: 
```
docker-compose run redis redis-cli -h redis
```

- The redis DB 1 stores the Github API cache.
- The redis DB 2 stores the Session tokens.
