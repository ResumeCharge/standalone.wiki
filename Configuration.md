# Docker
The default configuration options for the application should work out of the box. The environment variables used by the various components are described below.

# Configuration Options

`generator-service`
* DEPLOYMENT_SERVICE_PORT
    * The port of the `deployment-service` container
* USER_SERVICE_PORT
    * The port of the `user-service` container
* HEALTH_CHECK_ON_STARTUP
    * Set to `true` to enabled health checks, all other values (including null or when this environment variable is not set) will skip health checks.
    * Whether or not health checks will perfomed on application start. When set to `true` the application will attempt to ping both the `user-service` and `deployment-service` on startup. 
      If either the `user-service` or `deployment-service` don't respond within the time limit (default 1 minute) the `generator-service` will exit with error code 1.
* MONGO_DB_URI
    * URI used to connect to the MongoDB database
* LOG_LOCATION
    * The location to store the application logs
* RESOURCES_OUTPUT_ROOT
    * Where the generated static sites are stored temporarily before being uploaded to GitHub. The generated static sites are removed after being pushed to GitHub.
* STATIC_ASSETS_LOCATION
    * Where the templates used by the `generator-service` are found.
* USER_WEBSITE_ASSETS_LOCATION
    * Where the Resume PDF and Profile Picture images uploaded by the user are read from. Should match the same location as `deployment-service`
* USER_SERVICE_HOST
    * The hostname of the `user-service` container, should match the same name given to the container that runs the `user-service` application.
* DEPLOYMENT_SERVICE_HOST
    * The hostname of the `user-service` container, should match the same name given to the container that runs the `user-service` application.
* PORT
    * The port the `generator-service` application will use

`user-service`
* POSTGRES_HOST
    * Postgres host
* POSTGRES_PORT
    * Postgres port
* POSTGRES_USERNAME
    * Postgres username
* POSTGRES_DATABASE
    * Postgres database
* POSTGRES_PASSWORD
    * Postgres password
* SECRET_KEY
    * The value of secret key will be used to encrypt/decrypt GitHub tokens from the database
* PORT
    * The port the `user-service` application will use
* NODE_TLS_REJECT_UNAUTHORIZED
    * Controls whether TLS validation is enforced, TLS validation is not needed here as the application runs entirely withing the Docker container and does not communicate with the outside.
* LOG_LOCATION
    * The location to store the application logs


`deployment-service`
* MONGODB_URI
    * URI used to connect to the MongoDB database
* PORT
    * The port the `deployment-service` application will use
* USER_WEBSITE_ASSETS_LOCATION
    * Controls where the Resume PDF and Profile Picture images uploaded by the user are saved to
* NODE_TLS_REJECT_UNAUTHORIZED
    * Controls whether TLS validation is enforced, TLS validation is not needed here as the application runs entirely withing the Docker container and does not communicate with the outside.
* LOG_LOCATION
    * The location to store the application logs
* USER_SERVICE_HOST
    * The hostname of the `user-service` container, should match the same name given to the container that runs the `user-service` application.
* USER_SERVICE_PORT
    * The port of the `user-service` container

`web-app`
* REACT_APP_USER_SERVICE_PORT
    * The port of the `user-service` container
* REACT_APP_USER_SERVICE_HOST
    * The hostname of the `user-service` container, should match the same name given to the container that runs the `user-service` application.
* REACT_APP_DEPLOYMENT_SERVICE_PORT
    * The port of the `deployment-service` container
* REACT_APP_DEPLOYMENT_SERVICE_HOST
    * The hostname of the `deployment-service` container, should match the same name given to the container that runs the `deployment-service` application.