# Environment variables

The application configuration is handled with [dotenv](https://github.com/motdotla/dotenv).

## Setup variables

Copies and change the environment variables from the `.env.dist` file:

```
cp .env.dist .env

sed -i 's/\[GITHUB_CLIENT_ID\]/'$GITHUB_CLIENT_ID'/' .env
sed -i 's/\[GITHUB_CLIENT_SECRET\]/'$GITHUB_CLIENT_SECRET'/' .env
…
```

## Exhaustive list of variables

- SERVER_SECRET: secret used for sessions, set it to a long random string
- GITHUB_CLIENT_ID:  github application CLIENT_ID (see [github application](Github_application))
- GITHUB_CLIENT_SECRET: github application CLIENT_SECRET (see [github application](Github_application))
- GITHUB_POLL_TIMEOUT: control timeout when calling out github api (default: 60 seconds)
- SNOWSHOE_HOST: The host on which the application is bind - can contain the port as much as the hostname (e.g: 127.0.0.1:8080)
- SNOWSHOE_HOSTNAME: The hostname on which the application is bind (e.g.: 127.0.0.1)
- SNOWSHOE_APP_PROTOCOL: The application protocol, either "https" or "http"
- SNOWSHOE_APP_DISPLAY_PR_TITLE: Weither the application should display the PR titles
- PORT: The port on which to bind the server (e.g: 8080)
