This project allows you to set configuration values through environment variables. This allows us to easily deploy it within IDEs and Docker at the same time without depending on third-party resources. Here's a short overview of all available settings.

|Key|Description|Default|Required|
|---|-----------|-------|--------|
|`DATABASE_CONNECTION_STRING`|The database connection string for MongoDB (looks like `mongodb://example.com:27017`)|N/A|✅|
|`OAUTH_DISCORD_ID`|The client ID that's being used during the OAuth process|N/A|✅|
|`OAUTH_DISCORD_SECRET`|The client secret that's being used during the OAuth process|N/A|✅|
|`OAUTH_DISCORD_REDIRECT`|The redirect URL that's being used after the successful OAuth process|`http://localhost:8080/finishedlogin`|❌|
|`SECRET_KEY`|This secret key is being used for signing JWT tokens and encryption purposes|`mysuperdupersecretkey!123`|❌|
|`WEBHOOK_URL`| This is the URL used by the Webhook |N/A|✅|
## Add environment variables to IntelliJ IDEA
Go to `Run/Debug Configurations` -> Select the Tomcat configuration entry -> `Startup/Connection`
1. Check `Pass environment variables`
2. Add new environment variables to the list
3. Save and run

## Add environment variables to Docker
Please refer to [docker-compose](https://docs.docker.com/compose/compose-file/#environment).