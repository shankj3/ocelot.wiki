# The Cli 

Ocelot utilizes gRPC, so the `ocelot` client is robust. Never fear if you don't care for the command line though, we use `grpc-gateway` to also generate an http server. The swagger json file is [here](https://raw.githubusercontent.com/level11consulting/ocelot/master/models/pb/guideocelot.swagger.json).

## Installation

Add the following environment variables to your .bash_profile:
```
export ADMIN_HOST=10.111.0.33
export ADMIN_PORT=31000
```

or 

```
export ADMIN_HOST=ocy-admin-grpc.metaverse.l11.com
export ADMIN_PORT=443
```



If your operating system is windows, the output from the client will be colorless. If you are a mac/linux user and wish to disable the colorized output, you can set the environment variable `NO_COLOR`

The ocelot client can be downloaded here: 

[**Mac**](https://s3-us-west-2.amazonaws.com/ocelotty/mac-ocelot.zip), [**Windows**](https://s3-us-west-2.amazonaws.com/ocelotty/windows-ocelot.zip), [**Linux**](https://s3-us-west-2.amazonaws.com/ocelotty/linux-ocelot.zip)

Then unzip, and move the ocelot binary to `/usr/local/bin`

#### homebrew

If you are on a mac and use `brew`, there is a tap for the ocelot client. 

```bash
 $ brew tap level11consulting/ocelot
 ==> Tapping level11consulting/ocelot
 Cloning into '/usr/local/Homebrew/Library/Taps/level11consulting/homebrew-ocelot'...
 remote: Counting objects: 4, done.
 remote: Compressing objects: 100% (4/4), done.
 remote: Total 4 (delta 0), reused 2 (delta 0), pack-reused 0
 Unpacking objects: 100% (4/4), done.
 Tapped 1 formula (29 files, 68.8KB)
 $ brew install ocelot
 ==> Installing ocelot from level11consulting/ocelot
 ==> Downloading https://s3-us-west-2.amazonaws.com/ocelotty/mac-ocelot-0.4.2.zip
 Already downloaded: /Users/jesseshank/Library/Caches/Homebrew/ocelot-0.4.2.zip
    /usr/local/Cellar/ocelot/0.4.2: 3 files, 26.2MB, built in 1 second
```

After the initial download, you can run update the ocelot client with `brew upgrade ocelot`


## Initial configuration
### VCS Credentials 
Ocelot integrates with Bitbucket using OAuth2. Therefore, to use it you must generate Bitbucket credentials in your account if you wish to build private repositories. The `level11consulting` user's credentials are already added. 

### To add a new consumer for a Bitbucket account: 
- Sign in to account in Bitbucket
- Go to Bitbucket Settings
- Click the `OAuth` tab in `Access Management`
- Click the `Add consumer` button
- Add a consumer with these permissions:
   ![permissions for bitbucket](permissions_bb.png)
- For callback url enter `https://hookhandler.metaverse.l11.com` and save
- Take note of the client key and secret, you will need to upload those values to ocelot

### To add a new consumer for a Github account:
- Sign in to account in Github
- Go to Settings in the upper right-hand menu
- Click `Developer Settings` at the bottom of the list on the left
- Click `Personal access tokens`
- Click `Generate new token`
- Ensure that these permissions are checked:
    ![permissions for github](permissions_gh.png)
- Take note of the token, and write it down, as it cannot be retrieved from Github later.

### To add consumer credentials to Ocelot:  
You can either add them via stdin or via a file.
**File Method**:
Create a yaml file with your credentials for Bitbucket: 
```yaml
vcs:
  - clientId: <client id from bitbucket consumer>
    clientSecret: <client secret from bitbucket consumer>
    tokenURL: https://bitbucket.org/site/oauth2/access_token
    acctName: <account name in bitbucket> 
    subType: bitbucket
```

And to create a credentials file for Github
```yaml
vcs:
  - clientSecret: <Personal access token from Github>
    tokenURL:  https://github.com/login/oauth/access_token
    acctName: <account name in github>
    subType: github
```
NOTE: Currently you must add a clientId field to github credential files, see [Issue 195](https://github.com/shankj3/ocelot/issues/195).

Run `ocelot creds vcs add -credfile-loc /path/to/yaml` 
You can also run `ocelot creds vcs add` from the command line and it will prompt you for these values. 

## Creating an `ocelot.yml` file 
You can use the ocelot client to generate a skeleton `ocelot.yml` file by calling `ocelot init` in the terminal. Then you can just fill in the fields, (likely) add a few more stages, then commit it to your repository.  

If there is already an ocelot.yml in your current working directory, the client will error out. If you add the flag `--notify` to the `init` command, a notify section will also be added to the file so you can add the necessary slack fields and be on your merry way. If you add `--render-tag`, the `image` field will be swapped out for a `machineTag` field, signalling that this is a non-docker build. 

```bash
$ ocelot init
Successfully rendered an ocelot.yml file in the current directory
/Users/<user>/go/src/github.com/level11consulting/ocelot.yml

$ cat ocelot.yml
image:
buildTool:
branches:
  - master
env: []
stages:
  - name: ""
    trigger:
      branches: []
    script: []
    env: []
```

```bash
$ ocelot init --notify --render-tag
Successfully rendered an ocelot.yml file in the current directory
/Users/jesseshank/go/src/github.com/level11consulting/ocelot.yml
$ cat ocelot.yml
machineTag:
buildTool:
notify:
  slack:
    channel: ""
    identifier: ""
    on:
      - "FAIL"
branches:
  - master
env: []
stages:
  - name: ""
    trigger:
      branches: []
    script: []
    env: []
```


## Tracking your repository

When vcs credentials are first uploaded with `ocelot creds vcs add`, all repositories under that account are searched for the presence of the `ocelot.yml` file. If you wish to have ocelot track your 
repository after credentials have been added, you can run `ocelot watch -acct-repo <vcs_account>/<repo_name>`. You can also, from the directory of the project you wish tracked, run `ocelot watch`. 
Git commands will be run under the hood to detect the account and repository name. This will set up a webhook in VCS that will let ocelot know every time  

When webhooks are not a possibility, there is also an option to poll repositories for changes, by using `ocelot poll`.   
**To set up repo for polling**:   
```bash
11:18:00 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot master
$ ocelot poll -acct-repo <vcs_account>/<repo_name> -branches <branch1>,<branch2>,<etc>,<etc> -cron "* * * * *"
```  

The cron string will be be validated before uploading to the server, then a service called poller will check for changes on that cron interval. To see a list of repos that are being tracked via polling and when they were last checked for changes, run:  

```bash
11:18:13 jesseshank jessishank /Users/jesseshank
$ ocelot poll list
   
   +-------------------------------------------+-------------+----------------+-------------------+
   |                 ACCT/REPO                 | CRON STRING |    BRANCHES    |    LAST POLLED    |
   +-------------------------------------------+-------------+----------------+-------------------+
   | level11consulting/gg-report               | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ingress-service         | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ui-gg                   | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/dx-account              | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ad-admin-ui             | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ad-tms                  | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/wayfinding-task-service | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ocelot                  | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/ggmc-admin              | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/wayfinding-web          | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/ad-poc-service          | */3 * * * * | master,develop | 04/20/18 11:18:04 |
   +-------------------------------------------+-------------+----------------+-------------------+
```
 
## Git Detection

Ocelot utilizes git commands under the hood for detecting fields without having to insert a flag. If any of `-acct-repo`, `-hash`, `-acct` are required, you can forgo the flags when you are running the command from the repository directory you wish to be acting on.   
For example:   

```bash
15:09:06 jesseshank jessishank /Users/jesseshank 
$ ocelot status
You must either be in the repository you want to track, one of the following flags must be set: -acct-repo, -repo, -hash. see --help
15:09:08 jesseshank jessishank /Users/jesseshank 
$ cd code/test_ocelot/
15:10:05 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
$ ocelot status
no -hash flag passed, using detected hash df754b7c4b04dba0cc37481a26313fc9be4db7b3

status: PASS 
hash: df754b7c4b04dba0cc37481a26313fc9be4db7b3
account: jessishank 
repo: mytestocy

[pre-build-validation] took 1 seconds to PASS
[setup] took 2 seconds to PASS
[build] took 11 seconds to PASS
[moretestystuff] took 9 seconds to PASS
```
 
## Credentials
Credentials are stored securely using Vault. 

### Notify Credentials
**Notify cred upload is for ocelot cli > 0.3.0**  
To set up a new slack webhook, first create an [incoming webhook integration](https://my.slack.com/services/new/incoming-webhook/). 

You can then add the credential to ocelot: 
```bash
ocelot creds notify add \
    --url https://hooks.slack.com/services/generated/webhook/url \
    --acctname my_team_acct --identifier my_team_id 
```

To use them in your build, add the `notify` block to your `ocelot.yml`. Pick a channel to post the notification to, and **be sure** to 
set the `identifier` tag to the value you set when adding the slack credential.   

For example, a notify block that references the cred addition above could be:
```yaml
notify:
  slack:
    channel: "#buildstatuses"
    identifier: "my_team_id"
    on:
      - "PASS"
      - "FAIL"
```

### Repo Credentials 

For credentials relating to items within your build, such as docker, minio, or maven, you can upload using the `ocelot creds repo add` command.  

For example, with a docker repo in a nexus repository with the url `docker-nexus.my-org.com`: 
```bash
$ ocelot creds repo add
Username:  admin # <- docker login username
Subtype (nexus|docker|minio):  docker
Account Name:  level11consulting # <- vcs account name
Repo Domain for uploading repo artifacts:  docker-nexus.my-org.com
Password for Repo Integration: #<- e.g. admin123 
Identifier:  docker-nexus
```
With this credential uploaded, builds with the VCS account `level11consulting` will be logged in to the docker repository at `docker-nexus.my-org.com` with username `admin` and password `admin123`.

### SSH Credentials

You can upload an SSH private key to an account for use in the build. This is different than an SSH Key that is attached to a VCS Account for cloning. This would be for things like scp'ing files to vms, running remote commands as part of a deployment, etc. 

```bash 
$ ocelot creds ssh add --identifier SECRET_SSH_KEY --acctname level11consulting --sshfile-loc /Users/user/.ssh/id_rsa
```

the useage above, the ssh key will be accessible within the script as ~/.ssh/SECRET_SSH_KEY to use as an identity file.

### Kubeconfig 

A kubeconfig can be added to ocelot for deployment as a part of the ocelot.yml file. If a kubeconfig is attached to an account, every build running under that account will have it accessible under the identifier name in the kube directory 
for example: 
```bash
ocelot creds k8s add -acct level11consulting -kubeconfig=/home/user/kubeconfig.yaml -name cluster_name
```
The above upload will have a kubeconfig accessible under `~/.kube/cluster_name` in the container. It can be specified using the `--kubeconfig` parameter with `kubectl`


### Env

For more generic secrets injection, you can add environment variables to your VCS account in ocelot. These variables will be available for all builds under the account, and therefore must be uniquely named. 

```bash
ocelot creds env add -acct level11consulting FLAVORTOWN='X72BXHsdjk723!>E>>' DEPLOY_KEY=ad8231AND
```


## Logs
To get logs in your terminal, run `ocelot logs -hash=<hash>`. The hash flag allows for partial matching.   
For example: 

```bash
15:14:15 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
$ ocelot logs
no -hash flag passed, using detected hash df754b7c4b04dba0cc37481a26313fc9be4db7b3
SETUP | Setting up...
SETUP | {"status":"Pulling from jessishank/mavendocker","id":"latest"}
SETUP | {"status":"Digest: sha256:7ef7e30732c103cde7520369433505c46f299bd9f79db5d4be73da580b526701"}
SETUP | {"status":"Status: Image is up to date for jessishank/mavendocker:latest"}
SETUP | Creating container...
SETUP | Container created with ID 3dce6470ada195b915f66ae2ca74daa98ffbc5f970a08d4eb4d0fb3db1014a3d
SETUP | Container 3dce6470ada195b915f66ae2ca74daa98ffbc5f970a08d4eb4d0fb3db1014a3d started
SETUP | --2018-03-19 19:54:56--  http://docker.for.mac.localhost:9090/do_things.tar
SETUP | Resolving docker.for.mac.localhost (docker.for.mac.localhost)... 192.168.65.2
SETUP | Connecting to docker.for.mac.localhost (docker.for.mac.localhost)|192.168.65.2|:9090... connected.
SETUP | HTTP request sent, awaiting response... 301 Moved Permanently
SETUP | Location: https://s3-us-west-2.amazonaws.com/ocelotty/werker_files.tar [following]
SETUP | --2018-03-19 19:54:56--  https://s3-us-west-2.amazonaws.com/ocelotty/werker_files.tar
SETUP | Resolving s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)... 52.218.209.88
SETUP | Connecting to s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)|52.218.209.88|:443... connected.
...
...
...
Downloaded from central: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-digest/1.0/plexus-digest-1.0.jar (12 kB at 847 kB/s)
Downloaded from central: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-utils/3.0.5/plexus-utils-3.0.5.jar (230 kB at 8.2 MB/s)
BUILD | [INFO] Installing /df754b7c4b04dba0cc37481a26313fc9be4db7b3/target/exampleboot-0.0.1-SNAPSHOT.jar to /root/.m2/repository/com/trident/example/boot/exampleboot/0.0.1-SNAPSHOT/exampleboot-0.0.1-SNAPSHOT.jar
BUILD | [INFO] Installing /df754b7c4b04dba0cc37481a26313fc9be4db7b3/pom.xml to /root/.m2/repository/com/trident/example/boot/exampleboot/0.0.1-SNAPSHOT/exampleboot-0.0.1-SNAPSHOT.pom
BUILD | [INFO] ------------------------------------------------------------------------
BUILD | [INFO] BUILD SUCCESS
BUILD | [INFO] ------------------------------------------------------------------------
BUILD | [INFO] Total time: 9.719 s
BUILD | [INFO] Finished at: 2018-03-19T19:55:09Z
BUILD | [INFO] Final Memory: 25M/186M
BUILD | [INFO] ------------------------------------------------------------------------
CLEANUP | Performing build cleanup...
15:14:16 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
```

## Build Status

If you need a detailed overview of how each stage is progressing or where a stage failed, you can use the status command.  

Once a build has begun, you can easily get its status. 

```bash
16:15:16 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot re_queue_issue
$ ocelot status -hash 52

status: FAIL 
hash: 52a9eef26d247340371410583c713fd940e052e5
account: level11consulting 
repo: ocelot

[pre-build-validation] took 0 seconds to PASS
         * Passed initial validation ✓
[setup] took 29 seconds to PASS
         * pulled image golang:1.9 ✓
         * created build container ✓
         * downloading SSH key for level11consulting/ocelot...
         * successfully downloaded SSH key for level11consulting/ocelot  ✓
         * no integration data found for docker login so assuming integration not necessary
         * pulled image golang:1.9 ✓
         * created build container ✓
         * downloading SSH key for level11consulting/ocelot...
         * successfully downloaded SSH key for level11consulting/ocelot  ✓
         * completed setup stage ✓
[be_useful] took 0 seconds to PASS
         * completed be_useful stage ✓
[testing] took 59 minutes and 55 seconds to FAIL
         * failed to complete testing stage ✗: exit code was not 0

16:15:21 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot re_queue_issue
$ 
```

#### Ocelot Status Flags and Precedence    
- `-hash`: Get status of a specific hash. This takes precedence over other arguments.
- `-acct-repo`: Get the latest status of a specific project delineated by `<account name>/<repository>`. Takes precedence over `-repo`.
- `-repo`: Returns the status of all repositories starting with this repo string.    


## Build Summary
You can retrieve data on multiple past builds of a specific account/repo. This is useful if you're trying to see how the codebase is doing over time.   

`ocelot summary -acct-repo <account name>/<repo name>`  

You can also set the `-limit` flag to reduce or expand the number of results shown. The default limit is 5. 
 
```bash
$ ocelot summary --limit 3
Flag -acct-repo was not set, detecting account and repository using git commands
Detected: jessishank/mytestocy

+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
| BUILD ID |   REPO    |      BUILD DURATION      |     START TIME      | RESULT | BRANCH |                   HASH                   |
+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
| 140      | mytestocy | 1 minutes and 57 seconds | Mon May 21 12:33:10 | PASS   | test   | 938d7fc15115bf6431f95aa4f89fe142269c3237 |
| 73       | mytestocy | 10 seconds               | Sat May 12 12:35:39 | PASS   | test   | f59cf77fc8aad11b722d1a2d01eb8389708abf08 |
| 71       | mytestocy | 17 seconds               | Fri May 11 16:20:39 | PASS   | test   | f59cf77fc8aad11b722d1a2d01eb8389708abf08 |
+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
```

## Validate Configuration Locally

If you want to make sure that your `ocelot.yml` configuration is good to go, you can use the `ocelot validate` command to interact with the ocelot validator that the poller/hookhandler/admin services use. The command takes a positional argument of the `ocelot.yml` file, and it must be the last in the command entered. 

Like so: 
```bash
$ ocelot validate /home/mariannef/git/my-proj/ocelot.yml
```
The validator will tell you if your image is accessible and if the required fields in the yaml file are filled out. If you wish to check that your branch will build against the branch regex list set in your configuration, you can run with the `-branch` flag: 

```bash
$ ocelot validate -branch testing ocelot.yml
 BuildTool is specified ✓
 Connecting to docker to check for image validity...
 maven:3.5.3 exists ✓
 This branch would not build, the validation error was: branch testing not in the acceptable branches list: master, release\/.*
```
If you do not pass the positional argument of the file location of `ocelot.yml`, the client will attempt to detect one in your current working directory. 

## Trigger a build 

In the process of debugging a build, or before you set up tracking, you may wish to trigger a build yourself. To do so, you can use the `ocelot build` command. If you are in the repo directory, the account / last pushed hash can be detected for you. You must denote the branch with the `-branch` flag. 
```bash
$ pwd 
~/code/level11consulting/ocelot
$ ocelot build -branch master # will build last commit pushed from this local repository 
$ ocelot build -branch hummuna -latest # will build the remote HEAD of the branch hummuna using the bitbucket API
$ ocelot build -branch master -hash ab391mc9z38 # will build with the specified hash 
$ ocelot build -hash ab391mc9z38 # will attempt to get information by looking up the hash ab391mc9z38 in the ocelot database. If it is not found, an error will be returned asking for the branch flag 
```

