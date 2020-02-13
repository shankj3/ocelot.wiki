# Building Ocelot Server Components

The Ocelot server is decomposed into several services that may be run on a single-machine, or in a container engine, such as Kubernetes.

There is a `make` target for building these services into docker-compatible containers

### Ocelot services

|   Service   |                                     Description                                     |
|-------------|-------------------------------------------------------------------------------------|
| admin       | Recieves Ocelot cli gRPC calls                                                      |
| werker      | Pulls work of NSQ message queue, performs build                                     |
| hookhandler | Recieves signal for build, triggers werker                                          |
| poller      | Periodically checks for changes when running in a polling mode. Signals hookhandler |

## Build commands

When deploying from the source code, run the following commands to build

### generated code
`make proto` - Run the protobuf compiler to generate models. You will need to re-run this if you change any .proto files

### local / dev build

`make local` - For a development build
`make local-release` - For a release build (git info reflected in version info)

### container build

Container builds are performed in 2 steps.

#### Build the base builder container
The base container includes all of the golang dependencies that are shared between all services

`make docker-base` - This will create a container named `ocelot-base`

#### Build the service containers
`make docker-build` - Runs `docker-compose build`, requires docker-compose to be installed 

The service containers use a multi-stage docker build:
1. The first-stage uses the `ocelot-base` container, and compile an individual service. 
2. The second-stage bases off a smaller Alpine Linux container and copies the service binary into PATH of the container.

# Deploying an Ocelot server

The Ocelot components may run as local processes, or as docker containers. 

## External service dependencies
| External service | Description of usage                                                       | Required |
|:-----------------|:---------------------------------------------------------------------------|:---------|
| Consul           | Ocelot configuration, Vault backend                                        | Yes      |
| Vault            | Secrets storage                                                            | Yes      |
| Postgresql       | Ocelot logs                                                                | Yes      |
| Nsqd             | Receives, queues, and delivers messages to NSQ clients                     | Yes      |
| Nsqlookupd       | Manages topolgy information for NSQ clusters                               | Yes      |
| Nsqadmind        | WebUI to view cluster stats, perform administrative tasks for NSQ clusters | No       |
| Nexus            | self-hosted artifact repo                                                  | No       |

Configuration relies on a mix of environment variables, and key/value settings in Consul

## Consul configuration
### Ocelot-specific settings
| Key                                            | Expected Values                                        | Description                                                                                                                  |
| :--------------------------------------------- | :----------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `config/ocelot/storagetype`                    | One of the following: `postgres`, `filesystem`         |                                                                                                                              |
| `config/ocelot/postgres/db`                    | `<Ocelot Postgresql database name, e.g., postgres>`    | The name of the PostgreSQL database that Ocelot will use                                                                     |
| `config/ocelot/postgres/location`              | `hostname or IP for PostgreSQL server`                 |                                                                                                                              |
| `config/ocelot/postgres/port`                  | `PostgreSQL port#, e.g. 5432`                          |                                                                                                                              |
| `config/ocelot/postgres/username`              |                                                        | Ocelot's PostgreSQL user (Required if secretbackend=database - User should have CREATEROLE, and access to Ocelot's tables)   |
| `config/ocelot/postgres/vault/secretsengine`   | One of the following: `kv`, `database`                 | (Optional) The Vault secret engine we are using for PostgreSQL. Default value: kv                                            |
| `config/ocelot/postgres/vault/rolename`        | ex. `ocelot`, for vault path `databases/role/ocelot`   | The vault role name for reading dynamic postgres creds (Required if using `database` secretsengine)                          |

## Vault configuration
### If using Postgres w/ static credentials

| Key                                               | Expected Values        | Description                                                                               |
|:--------------------------------------------------|:-----------------------|:------------------------------------------------------------------------------------------|
| `secret/data/config/ocelot/postgres/clientsecret` | `<plaintext password>` | The plaintext password for the corresponding PostgreSQL username + database put in Consul |

### If using Postgres w/ dynamic credentials

Dynamic credentials refers to using Vault's [database secret engine](https://www.vaultproject.io/docs/secrets/databases/index.html) for Postgres - as a way to use generated/unique credentials per service, instead of the same username/password. Vault will manage + maintain native Postgres users on behalf of Ocelot, but you need to give Vault a Postgres user with enough privileges.

#### Enable Vault database backend
    $ vault secrets enable database
    Success! Enabled the database secrets engine at: database/

#### Configure Vault to use Postgres plugin w/ privileged Postgres Ocelot user
This command is for a PostgreSQL server where our Ocelot database is named `ocelot` in the schema `ocelot`. Additionally, we _revoke_ this user's access to the default `public` schema.

    $ vault write database/roles/ocelot \
        db_name=ocelot \
        creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; \
        REVOKE ALL ON SCHEMA public FROM \"{{name}}\"; \
        GRANT ocelot TO \"{{name}}\";" \
        default_ttl="10m" \
        max_ttl="1h"

Vault will generate unique PostgreSQL users that

## Runtime configuration environment Variables for Ocelot
Ocelot services rely on some environment variables, as well as Consul for configuration. 

| Environment Variable | Expected Values | Used by Ocelot service/dependency  |
|:---------------------|:----------------|:-----------------------------------|
| `VAULT_TOKEN`        |                 | admin, hookhandler, werker, poller |
| `VAULT_ADDR`         |                 | admin, hookhandler, werker, poller |
| `CONSUL_HTTP_ADDR`   |                 | werker                             |
| `CONSUL_HOST`        |                 | admin, hookhandler, werker, poller |
| `NSQLOOKUPD_IP`      |                 | admin, hookhandler, werker, poller |
| `NSQD_IP`            |                 | admin, hookhandler, werker, poller |
| `REGISTER_IP`        |                 | werker                             |
| `LOG_LEVEL`          |                 | hookhandler                        |
| `DBHOST`             |                 |                                    |
| `ADMIN_HOST`         |                 | Ocelot cli                         |
| `ADMIN_PORT`         |                 | Ocelot cli                         |
| `NO_USE_TLS`         | true, false     | Ocelot cli                         |
| `USE_TLS`            | true, false     | Ocelot cli                         |


