# Steps to set up dev env on **OS X**

## Dependencies
You'll need java 1.8 (not 1.9 or 10), gradle, grails, PostgreSQL

## To install
1. Install Postgres from https://postgresapp.com/

2. Make sure JAVA_HOME is not set

3. Install sdkman, gradle and grails
    ```
    # install sdkman...
    curl -s "https://get.sdkman.io" | bash

    sdk install java
    sdk install gradle
    sdk install grails

    ```

4.  Database config

Don't know what to do here yet.

4. Start grails
    ```
    grails
    ```
    Then at the `grails>` prompt, type `run-app` and browse to localhost:8080.  There seem to be a ton of errors.