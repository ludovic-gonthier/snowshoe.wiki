# Github application

## Creation

Here is the Github help page explaining how to [create an application on Github](https://github.com/settings/applications/new).

For the field `Authorization callback URL` follow this pattern: `<your.domain.com>/auth/github/callback`, for Snowshoe to be able to log in to github.
After the application creation, note the **Client ID** and the **Client Secret** and set the environment variables in .env (we use [dotenv](https://github.com/motdotla/dotenv)) file

## Application scope

For Snowshoe to correctly work, the following application scope must be set:

- **repo**
- **user**
- **read:org**
