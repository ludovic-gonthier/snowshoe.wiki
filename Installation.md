# Installation

There is three ways to install **SnowShoe**:

 - [From scratch](#from-scratch)
 - [Using Docker](#from-docker)
 - [Using Heoroku](#from-heroku)

After installing the application, take care to:
 - Set the correct [environment variables](Environment_variables)
 - Create a [github application](Github_application)

### From scratch

First clone the repo:

``` sh
git clone git@github.com:ludovic-gonthier/snowshoe.git
```

If you do not have NodeJS installed yet, we recommend you use [Nvm](https://github.com/creationix/nvm) :

``` sh
cd snowshoe
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash

## Install the correct node version
nvm install
## Or use the already installed version
nvm use
```

Then install the project dependencies:

``` sh
npm install
```

Create a [Github application](Github_application)
Set the correct [environment variables](Environment_variables)

And then lauch the application:
```
# from the root directory, launch the default task
./node_modules/.bin/gulp
```

The default gulp task launches the `clean`, `reactify` and `server` tasks in that order.

### From Docker

*Still under construction*

A Docker image is automatically built with the last version of the master branch.
You can run your container directly from this image:

```
docker build -t ludovic-gonthier/snowshoe .
docker run -ti -p "8081:8080" -e "GITHUB_CLIENT_ID=$GITHUB_CLIENT_ID" -e "GITHUB_CLIENT_SECRET=$GITHUB_CLIENT_SECRET" -e "SERVER_HOST=localhost:8081" ludovic-gonthier/snowshoe
```

### From Heroku

You can deploy a sandbox or production instance using the following button.

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)

Once it is created update the [environment variables](Environment_variables) on heroku configuration page.
