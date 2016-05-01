# Environment variables

The application configuration is handled with [dotenv](https://github.com/motdotla/dotenv).

Copies and change the environment variables from the `.env.dist` file:

## Exhaustive list of variables

- NODE_ENV: The node environment

- SERVER_SECRET: secret used for sessions, set it to a long random string
- SERVER_HOST: The host on which the application is bind - can contain the port as much as the hostname (e.g: 127.0.0.1:3000) 
- SERVE_PORT: The port on which to bind the server (e.g: 3000)

- GITHUB_CLIENT_ID:  github application CLIENT_ID (see [github application](Github_application))
- GITHUB_CLIENT_SECRET: github application CLIENT_SECRET (see [github application](Github_application))

- RABBITMQ_HOST: The rabbitmq host
- RABBITMQ_PORT: The rabbitmq port
- RABBITMQ_USER: The rabbitmq user
- RABBITMQ_PASSWORD: The rabbitmq password to use

- REDIS_HOST: The redis host
- REDIS_PORT: The redis port
- REDIS_PASSWORD: The redis password to use
