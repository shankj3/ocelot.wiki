# Bitbucket

## Step-by-step guide
Full Documentation is available on the ocelot wiki, which will describe in depth the full possible configuration of your ocelot.yml file, as well as all client interactions you can make. 

This will be a walkthrough of setting up  your Bitbucket repository for consumption by Ocelot. 

## 1. Client Download 
Install the ocelot client using instructions on the [wiki](https://github.com/shankj3/ocelot/wiki/client#installation). 

## 2. Credentials
Ocelot integrates with Bitbucket using OAuth2. Therefore, to use it you must generate Bitbucket credentials in your account if you wish to build private repositories.

### To add a new consumer for an account:

Create consumer using [initial configuration tutorial](https://github.com/shankj3/ocelot/wiki/client#initial-configuration).

After creating the consumer in Bitbucket, you then use the client to create a credential:  

```bash
$ ocelot creds vcs add
Client ID:  QEBYwP5cKAC3ykhau4  # <- at this prompt type the client key given to you by bitbucket when you created consumer
Type:  bitbucket
Account Name:  jessishank #<- bitbucket account name 
OAuth token URL for repository:  https://bitbucket.org/site/oauth2/access_token
Secret for OAuth: #<- at this prompt enter the client secret given by bitbucket
```

## 3. Create build configuration file
How a build is executed in ocelot is driven by a configuration file at the root of the project: ocelot.yml. Detailed documentation on the build file and its fields can be found [here](https://github.com/shankj3/ocelot/wiki/build_configuration). To first create the configuration file, change to the directory of your project in a terminal and run `ocelot init`. This will generate an empty ocelot.yml in your current working directory, with one stage and aempoty fields for you to fill in. If you wish to also generate slack notifications on build status, run `ocelot init --notify`. If you are running builds that cannot be run in a docker container, and thus need to use the `machineTag` field instead of image, the flag `--render-tag` will swap out those fields for you.  

Once your file is generated, fill it in with the shell commands the will comprise your build. 

### basic gradle build
A typical java project will build/test/create docker image using gradle, and push to a docker repository. 

#### Top level fields

1. image:  Gradle builds a docker image and it is hosted in dockerhub, so we can use that. 
2. buildTool: will be set to whatever build tool you use, in this case, gradle 
3. branches: set to ALL if you want every branch to be built, or add a list of acceptable branches or some regex patterns to match on. 

```yaml
image: gradle:4.7
buildTool: gradle
branches:
  - ALL
```

#### Stages
We need to install docker on the container first, so our first stage will be to install docker:
install docker stage

```yaml
stages: 
- name: install docker
    script:
      - curl https://get.docker.com | sh
```

Next, we actually execute gradle to run tests and build the docker image for the service 
 build stage

```yaml
  - name: build
    env:
      - "DB_HOST=172.17.0.1"
    script:
      - gradle clean build docker
```

Now we should probably put these images somewhere 
tag & push stage - uses uploaded docker credentials detailed in the [repo docs](https://github.com/shankj3/ocelot/wiki/client#repo-credentials).

```yaml
  - name: tag & push
    script:
      - docker tag com.internal.poc/app:latest docker.internal.com/poc-app:$GIT_HASH_SHORT
      - docker tag com.internal.poc/app:latest docker.internal.com/poc-app:latest
      - docker push docker.internal.com/poc-app:latest
      - docker push docker.internal.com/poc-app:$GIT_HASH_SHORT
```

Aaaand maybe deploy it to a kubernetes environment if it matches the develop branch. 
deploy stage - uses [uploaded kubeconf credentials](https://github.com/shankj3/ocelot/wiki/client#kubeconfig).

```yaml
  - name: deploy
    env:
      - "KUBECONFIG=/root/.kube/company_kubeconfig"
    trigger:
      branches:
        - develop
    script:
      - kubectl -n dev set image deployment/poc-app poc-app=docker.internal.com/poc-app:$GIT_HASH_SHORT
      - echo "waiting for rollout to succeed..."
      - kubectl -n dev rollout status deploy poc-app
```

At this point, we could say we are done. When a build is triggered, these stages will be executed sequentially, and if any of them fail, so will this build. If they don't, you'll have some new images in nexus every time you push, and if you pushed to the develop branch, you will see new code running in the dev kubernetes namespace.

```yaml
image: gradle:4.7
buildTool: gradle
branches:
  - ALL
stages: 
- name: install docker
  script:
    - curl https://get.docker.com | sh
- name: build
  env:
    - "DB_HOST=172.17.0.1"
  script:
    - gradle clean build docker
- name: tag & push
  script:
    - docker tag com.level11.poc/app:latest docker.internal.com/poc-app:$GIT_HASH_SHORT
    - docker tag com.level11.poc/app:latest docker.internal.com/poc-app:latest
    - docker push docker.internal.com/poc-app:latest
    - docker push docker.internal.com/poc-app:$GIT_HASH_SHORT

- name: deploy
  trigger:
    branches:
      - master
  script:
    - kubectl -n dev set image deployment/poc-app poc-app=docker.internal.com/poc-app:$GIT_HASH_SHORT
    - echo "waiting for rollout to succeed..."
    - kubectl -n dev rollout status deploy poc-app
```

#### Notify
As it stands, there is an issue with this configuration: if the build fails, you wouldn't know unless you ran some commands to see the status of it. Let's remedy that with a notify section (fields are explained in detail [here](https://github.com/shankj3/ocelot/wiki/client#notify-credentials); this example also assumes the notify credentials have been inserted as described here).   

Say we have a channel builds that should recieve all build statuses. We can use the already uploaded slack webhook url with the identifier L11 to set up our notify configuration. 

```yaml
notify:
  slack:
    channel: "#builds"
    identifier: "L11"
    on:
      - "FAIL"
```

Excellent. Now the #builds channel will get notified every time a build fails, and we have a complete ocelot.yml! Sweet!

```yaml
image: gradle:4.7
buildTool: gradle
notify:
  slack:
    channel: "#ad-builds"
    identifier: "L11"
    on:
      - "FAIL"
branches:
  - ALL
stages: 
- name: install docker
  script:
    - curl https://get.docker.com | sh
- name: build
  env:
    - "DB_HOST=172.17.0.1"
  script:
    - gradle clean build docker
- name: tag & push
  script:
    - docker tag com.level11.poc/app:latest docker.internal.com/poc-app:$GIT_HASH_SHORT
    - docker tag com.level11.poc/app:latest docker.internal.com/poc-app:latest
    - docker push docker.internal.com/poc-app:latest
    - docker push docker.internal.com/poc-app:$GIT_HASH_SHORT

- name: deploy
  trigger:
    branches:
      - master
  script:
    - kubectl -n dev set image deployment/poc-app poc-app=docker.internal.com/poc-app:$GIT_HASH_SHORT
    - echo "waiting for rollout to succeed..."
    - kubectl -n dev rollout status deploy poc-app
```

## 4. Test it out
To try out the build:

commit the ocelot file and push it up to remote
Execute  `ocelot build -branch <your_branch_here>` from project directory to trigger a build 

```bash
15:34:34 jesseshank jessishank /Users/jesseshank/code/poc-service master
$ ocelot build -branch master
no -hash flag passed, using detected hash e1c295a50b377e6d44883e3a086a0edb5a3adb7f
Flag -acct-repo was not set, detecting account and repository using git commands
Detected: level11consulting/poc-service
Searching for VCS creds belonging to level11consulting/poc-service...
Successfully found VCS credentials belonging to level11consulting/poc-service ✓
Validating VCS Credentials...
Successfully used VCS Credentials to obtain a token ✓
Looking in previous builds for e1c295a50b377e6d44883e3a086a0edb5a3adb7f...
Found a previous build starting with hash e1c295a50b377e6d44883e3a086a0edb5a3adb7f, now building branch master ✓
Retrieving ocelot.yml for level11consulting/poc-service...
Successfully retrieved ocelot.yml for level11consulting/poc-service ✓
Storing build data for level11consulting/poc-service...
Build started for e1c295a50b377e6d44883e3a086a0edb5a3adb7f belonging to level11consulting/poc-service ✓
```

Run ocelot status from within the project directory to get current status of the latest hash build (the one you just triggered)

```bash
15:36:10 jesseshank jessishank /Users/jesseshank/code/poc-service master
$ ocelot status
no -hash flag passed, using detected hash e1c295a50b377e6d44883e3a086a0edb5a3adb7f

status: Queued and waiting to be built
hash: e1c295a50b377e6d44883e3a086a0edb5a3adb7f
account: level11consulting
repo: poc-service


15:36:10 jesseshank jessishank /Users/jesseshank/code/poc-service master
$ ocelot status
no -hash flag passed, using detected hash e1c295a50b377e6d44883e3a086a0edb5a3adb7f

status: Running
hash: e1c295a50b377e6d44883e3a086a0edb5a3adb7f
account: level11consulting
repo: poc-service

[pre-build-validation] took 0 seconds to PASS
   * Passed initial validation ✓
```


Once the status is Running or has already completed, you can retrieve the logs by running ocelot logs 

```bash
15:42:09 jesseshank jessishank /Users/jesseshank/code/poc-service master
$ ocelot logs -build-id 552 | head
SETUP | Setting up...
SETUP | {"status":"Pulling from library/gradle","id":"latest"}
SETUP | {"status":"Digest: sha256:5e201ab90d57682c1d382727e82b9f1a8ccf407643a62b7dae621dc8fea378d0"}
SETUP | {"status":"Status: Image is up to date for gradle:latest"}
SETUP | Creating container...
SETUP | Container created with ID 378f5d34ad228dfc4e3e597d84c83bbff4d78fe16824e7ebb4adbcce4f794a49
SETUP | Container 378f5d34ad228dfc4e3e597d84c83bbff4d78fe16824e7ebb4adbcce4f794a49 started
SETUP | --2018-05-28 22:36:12--  http://172.17.0.1:9090/do_things.tar
SETUP | Connecting to 172.17.0.1:9090... connected.
SETUP | HTTP request sent, awaiting response... 301 Moved Permanently
# ...
# many lines of output
# ...
CLEANUP | > Task :store:dockerRemoveContainer
CLEANUP | commerce-db
CLEANUP |
CLEANUP | BUILD SUCCESSFUL in 1s
CLEANUP | 7 actionable tasks: 7 executed
```

## 5. Set up tracking

Much more information is available in the [tracking section](https://github.com/shankj3/ocelot/wiki/client#tracking-your-repository).

If the build is to your liking, set up polling for the repository. The below command will set up polling for poc-service to check for changes on master and develop on a 3 minute interval. 
```bash
11:18:00 jesseshank jessishank /Users/jesseshank/ master
$ ocelot poll -acct-repo level11consulting/poc-service -branches master,develop -cron "*/3 * * * *"
```

## 6. profit 
That's pretty much it. Your repository is now tracked by ocelot. There are a lot more commands you can run to interact with the admin server, and they are described in depth in the wiki on the client. You can find it here: [https://github.com/shankj3/ocelot/wiki/client#the-cli](https://github.com/shankj3/ocelot/wiki/client#the-cli).

