# Components 

Currently the `hookhandler`, `admin`, and `poller` services can be deployed onto kubernetes using `helm`. The chart code is located in the repository at `deploy/helm/ocelot`, where you will find a README with the configuration documentation.  

The `werker` node cannot currently be deployed into kubernetes. It is recommended that it be deployed onto its own VM, especially when using the `docker` builder implementation as docker is greedy and most builds include a docker build within them. More optimizations will follow to make this less of a necessity. 

## admin 

Admin recieves all calls from the ocelot client and ocelot frontend. It is used to create credentials, trigger builds, create webhooks, and view results of builds. Builds and credentials are stored in postgres, and secrets are stored in Vault. 

## hookhandler 

Hookhandler is the service that recieves webhooks from VCS systems like github. Currently it only supports bitbucket and github for webhook reception. The service will parse webhook push and pullrequest events and put them on the build queue. Only pull request events that are create or update will result in a build, not if new comments or descriptions are added. 

## poller 

The poller service is packaged up in a docker image. It consists of two components in an ubuntu container: a service that is attached to NSQ and listens for `poll_please` events, and a binary that runs on cron jobs to check for changes in repos. 

### NSQ Poll Component
This component attaches to NSQd to listen for `poll_please` and `no_poll_please` events that are sent from the `admin` service. When it recieves a `poll_please` event with the repo to track, which branhces to track, and at what cron interval to track them, it will write out a cron job to the docker container. When a message is recieved on `no_poll_please`, it will remove the cron job. 

### Change Checker Component
This component is a binary in the container that is run in the cron job to look for any recent changes on whichever branches are being tracked. When it is run, it will look in the database at that repository to see if the HEAD commit of the related branch is the same as the one logged in the database. If it is, then no action is taken. If the commit hashes are different, then changecheck will build out a list of commits that starts at the most recent HEAD and ends at the last commit hash entry in the database for that branch. That will be the list of commits that are used to trigger stages off of. With all the commit data now in tow, changecheck will generate out a werker build task object and put it on the queue for the `werker` service to process. Finally, the database will be updated to reflect the most recently checked commit hash. 


## werker 

The werker component performs the actual builds. It will take messages off of the NSQ queue, use Vault to render any secrets required for the build into the build environment, and notify / store the results of the build. 

### Werker Health Checker 

To prevent builds from being picked up off the queue when there are not adequate services to either build them or report them, the `werker` service has a notion of health checking. By default, it will check on an interval the connection to storage, vault, and consul. If any of these connections are corrupted, the werker will go into a failing state and refuse to pick up new builds. This will be reflected in the werker logs as well as by prometheus metrics: `ocelot_werker_paused{failed_dependency="store|remoteConfig|diskUtility"}`. 

The failure of a build by external factors can also be determined by the amount of disk space left on the host. This is especially true for docker builds, but can be applied to exec builds as well. To mitigate this issue, `werker` can be configured to also check disk space of a path to ensure that there is adequate room for new docker builds. Two flags will configure this: `disk-pause-path` and `disk-pause-threshold`. If the `disk-pause-path` is set, then the werker will examine the free space available at that path. If the free space is less than the `disk-pause-path` (default 1GB), then the werker will stop. **It is *highly* recommended that this value be set for all docker werker nodes, as disk space will fill up fast if not adequately maintained, and it will fail builds if there is not enough room.**

### Deployment

The building service can be deployed in different modes: 
  - `docker` for building in docker containers
  - `exec` for building on the machine it is deployed 
  - `ssh` for building on a remote machine  

The **docker** deployment can be deployed via ansible using [this role](https://github.com/level11consulting/ocelot-werker). 

Regardless of the type, there are multiple configurations that can be made, either with command line flags or environment variables. 

#### Werker Global Configuration

| Flag                 | Environment Variable   | Description                                                                                                                                      | Default   |
| :------------        | ---------------------- | -------------                                                                                                                                    | --------- |
| `consul-host`          | CONSUL_HOST            | address of consul to connect to for database configuration and storing build data                                                                | localhost |
| `consul-port`          | CONSUL_PORT            | port of consul to connect to for db configuration and storing build data                                                                         | 8500      |
| `type`                 | TYPE                   | type of werker to create: `docker exec ssh`                                                                                                      | docker    |
| `register-ip`          | REGISTER_IP            | ip to write into configuration so that admin can locate active builds on the werker machine. this is for streaming live logs and killing builds. | localhost |
| `log-level`            | LOG_LEVEL              | level to set werker logger at                                                                                                                    | `info`      |
| `grpc-port`            | GRPC_PORT              | port to set the gRPC server on. the gRPC server in the werker is for killing builds and streaming live logs                                      | 9099      |
| `name`                 | NAME                   | name to register with in consul                                                                                                                  | hostname  |
| `healthcheck-interval` | HEALTHCHECK_INTERVAL   | interval in seconds to check for dependent services (consul, db, disk space) to be up                                                            | 60        |
| `disk-pause-path`      | DISK_PAUSE_PATH        | location of filepath to check for disk usage in healthy maintainer. If this is not set, then disk usage will not be analyzed [see docs](https://github.com/shankj3/ocelot/wiki/components#werker-health-checker)                    | -         |
| `disk-pause-threshold` | DISK_PAUSE_THRESHOLD   | about of free disk that must be availbable, otherwide the werker will stop building                                                              | 1G        |

---

There are also more specific configurations, depending on the type of werker that is deployed. 

#### SSH Specific Configuration 


the SSH implementation will execute the build commands on a remote host. 

To use this and get expected results, make sure to configure `sshd` correctly on the remote host. 

**the machine that will be ssh-ed to for build execution needs these things modified**: 
 - `/etc/ssh/sshd_config`
    - `AcceptEnv LANG *`
        - this is required so that you can pass environment variables to the ssh session
    - `PermitUserEnvironment yes`
        - see above reason 
- `echo "PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/sbin:/usr/local/bin" >> ~/.ssh/environment` 
    - at least for mac, not all the normal bin paths are put on the ssh session's path, so you have to add a few and put it in the `~/.ssh` directory of the user you will be connecting as

if you select `-type=ssh`, then you must configure the connection setting

| Flag            | Environment Variable   | Description                                                             | Default   |
| :------------   | ---------------------- | -------------                                                           | --------- |
| `ssh-host`        | SSH_HOST               | host to connect to for performing builds on                             | -         |
| `ssh-port`        | SSH_PORT               | ssh connection port                                                     | 22        |
| `ssh-private-key` | SSH_PRIVATE_KEY        | location of private key (e.g. `~/.ssh/id_rsa`) for connection to server | -         |
| `ssh-user`        | SSH_USER               | user to connect as                                                      | root      |
| `ssh-password`    | SSH_PASSWORD           | password for ssh user, if no private key                                | -         |

#### Exec Specific Configuration 


This implementation will shell out commands to the host machine. Use this when you can't build in a docker container *cough ios*. It will not be as clean as the entire environment will not be destroyed upon completion of the build. 

For builds that will execute on the host that werker is running on, there is only one flag and its complementary environment variable, `-tags` / `TAGS`. When tags are supplied, the werker node will only look for builds that have been queued up under that specific tag. You can see how that plays out in the `ocelot.yml` [here](https://github.com/shankj3/ocelot/wiki/build_configuration#non-docker-builds). 


If running for *ios*, then you can run it as a LaunchDaemon.  

Example plist:  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- SessionCreate will allow the werker agent to use the chosen user's keychain for ios signing -->
    <key>SessionCreate</key> 
    <true/>
    <key>EnvironmentVariables</key>
    <dict>
           <key>CONSUL_HTTP_ADDR</key>
           <string>http://z.z.z.z:8500</string>

           <key>CONSUL_HOST</key>
           <string>z.z.z.z</string>

           <key>CONSUL_PORT</key>
           <string>8500</string>

           <key>NSQLOOKUPD_IP</key>
           <string>y.y.y.y</string>

           <key>NSQLOOKUPD_PORT</key>
           <string>4151</string>

           <key>NSQLOOKUPD_TCP_PORT</key>
           <string>4150</string>

           <key>VAULT_ADDR</key>
           <string>https://vault-addr</string>

           <key>VAULT_TOKEN</key>
           <string>vault-xxx-token</string>

           <key>LOOPBACK_IP</key>
           <string>localhost</string>

           <key>HOME</key>
           <string>/Users/build-user</string>
           <key>PATH</key>
           <string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    </dict>
    <key>UserName</key>
    <string>build-user</string>
    <key>Label</key>
    <string>com.werker.service</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>-c</string>
        <string>/usr/local/bin/werker -register-ip=external-ip -type=exec -tags=ios,baremetal -log-level=debug</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/var/tmp/werker.stdout</string>
    <key>StandardErrorPath</key>
    <string>/var/tmp/werker.stderr</string>
</dict>
</plist>
```

#### Docker Deployment Configuration
This implementation of the werker will spawn docker containers for its builds, and destroys them upon build completion. It is the most efficient to run as a systemd service. **It is best practice to remember to set DISK_PAUSE_PATH to the docker data directory for watching disk usage and pausing builds if there isn't enough space**

The service file could look as follows: 
```
[Unit]
Description=ocelot werker agent

[Service]
EnvironmentFile=/etc/werker/environment
ExecStart=/usr/bin/werker
Restart=always
RestartSec=3

[Install]
```

With an environment file to drive configuration: 
```
VAULT_TOKEN="token"
VAULT_ADDR="vault-addr"
CONSUL_HTTP_ADDR="http://localhost:8500"
CONSUL_HOST="localhost"
CONSUL_PORT="8500"
NSQLOOKUPD_IP="10.1.x.x"
NSQLOOKUPD_PORT="4151"
REGISTER_IP="${externally_accessible_ip}"
LOG_LEVEL="debug"
PATH_PREFIX=""
DISK_PAUSE_PATH="/var/lib/docker" # wherever your docker is configured to store its data
DISK_PAUSE_THRESHOLD="2G"
```
