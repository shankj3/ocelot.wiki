# `ocelot.yml`
Ocelot uses a file in the root of a git project to configure how to build, `ocelot.yml` 

Once you write the ocelot file, you can validate using `ocelot validate -file-loc=/path/to/ocelot.yml`

```yaml
image: jessishank/mavendocker
buildTool: maven
notify:
  slack:
    channel: "@jessishank"
    identifier: "ocelot-base"
    on:
      - "PASS"
      - "FAIL"
branches:
- master
env:
  - "MYENVVAR=1"
stages:
   - name: build
     env:
      - "BUILDENVVAR=2"
     script:
        - mvn clean install     
   - name: build2
     script:
        - docker build -t "docker.metaverse.l11.com/myrepo:v2_$GIT_HASH" .
        
   - name: docker push 
     script:
        - docker push "docker.metaverse.l11.com/myrepo:v2_$GIT_HASH"
        
   - name: echo_things
     script:
        - echo "$GIT_HASH"
        - echo "MYENVVAR"
   - name: deploy
     trigger:
       branches:
         - rc_v.*
     script: 
        - echo "on branch master, deploying..."
        - kubectl set image deploy/mydeployment mydeployment=docker.metaverse.l11.com/mydeployment:latest
        - kubectl rollout status deploy/mydeployment
``` 

### Top level fields
|  key  | significance | required |
|--- |--- |--- |
| `image` | Image to run the build on. Can be a custom built image in a private repo or one on dockerhub.  |  If machineTag not present  |
| `machineTag` | **For builds that can't run in docker containers!** What type of werker node this build can run on, ie **ios**  see `Non-docker builds` below |  If image not present  |
| `buildTool` | Flag that drives integration. If buildTool is maven, then a `settings.xml` will be generated with repository credentials  |  Yes |
| `notify` | Configuration for notifying on the status of builds  |  No |
| `branches` |  A list of branches to build. If the branch pushed does not match a value in this list, it wil not be built. *Regex supported* | Yes  |
| `env` |  List of environment variables that will be injected into the container on startup. The environment variables from this list will be available for all stages in the build.  |  No  |
| `stages` | List of stages that comprise the build and deployment. There must be on `build` stage, which is connected to the `buildTool` flag  | Yes  |

### Stage fields  

|  key  | significance | required |
|--- |--- |--- |
| `name` |  Name of stage. Stages will be returned when running various `ocelot` commands for more detail on running builds.  |  Yes  |
| `script` |  List of commands to run that comprise that stage. If these commands return an exit code other than zero, it is recorded as failed. | Yes  |
| `env` |  List of environment variables to inject for current stage. |  No  | 
| `trigger`| Block that defines the conditions in which a stage will be run. Currently, a list of branches can be passed, and the stage will only execute if the build branch is in this list (*Regex supported*).| No |
| `triggers` | List of sentence-like trigger conditions in which a stage will be run. [triggers section](./build_configuration#triggers) | No | 


### Slack notify fields
|  key  | significance | required |
|--- |--- |--- |
| `identifier` |  The identifier you assigned to the notify cred when it was uploaded via `ocelot creds notify add` | Yes  |
| `channel` |  Which channel to post slack notification to. If this is blank, it will default to the channel that was chosen when the webhook was created  |  No  | 
| `on`| What statuses to send notification on, must be PASS or FAIL or both | Yes |


Notifications are configured using the `notify` block in the `ocelot.yml` file. Currently only slack notifications are supported.

```yaml
image: alpine:latest
buildTool: go
notify:
  slack:
    channel: "#building"
    identifier: "ocelot-base"
    on:
      - "PASS"
      - "FAIL"
``` 

In the case above, the slack webhook url uploaded with the identifier `ocelot-base` will be used to notify the channel `building` when the build either passes or fails. So no matter what, your slack will light up.

## Conditional stages  

Some stages only need to be run under certain conditions. There are two ways to accomplish that: the old way (trigger block, branches only) and the **new** way, which is for filepath checking, commit message checking, and branch checking all wrapped into one. 

### `trigger`

With the old school `trigger` block, you can set stages to only run when the active branch (regex) matches one of the branches in the `branches` list. 
```yaml
  trigger:
    branches:
      - master
      - release\/.* 
```

In this example, only `master` or `release/.*` branches will result in this stage being run 

### `triggers` 

With the new triggers field, you can supply an array of quasi-sentences with certain tokens to set conditions on the stage. 

#### Condition Types

>#### caveat for commit text / filepath changed stage triggering
> This will always work if ocelot is building via webhook, as webhooks will include every commit that was included in the push event. However, if the build is generated using the `poller` service, and the commit datetime is *earlier* than that of the last commit checked in the poller service, the full commit history may not be available. This will likely only happen when there is a merge event, and the branch that is being merged into `master` or `develop` has been around long enough that  `master`/`develop` has already been updated. When the two trees are merged, the older commmits that were in the feature branch will inserted into the new tree *before* the latest head commit of master. Therefore, when the change list is generated, it stop at the last head before the merge, and miss the older commits. For more of an understanding how poller works, see the [component documentation](https://github.com/shankj3/ocelot/wiki/components/poller).

##### filepaths 

To restrict the stage to certain filepaths, use the `\filepath` directive 
```yaml
triggers:
# if files in src/main/java and src/test/java are changed, then this stage will execute
- \filepath src/main/java && src/test/java
```

##### branch 

To restrict the stage to certain branches, use the `\branch` directive
```yaml 
triggers:
# if branch is master or develop, then this stage will execute
- \branch master||develop 
```

##### commit messages

Use the `\text` directive to restrict the stage run to specific strings in commit messages. All the commit messages will be searched, and if there is a match for the value defined by `\text`, then the stage will execute   


```yaml
triggers:
# only run stage if one of the commit messages contains schema_changed
- \text schema_changed
```

##### operators for a single directive type


If there are multiple filepaths and they need to be logically grouped, combine values with `||` for *OR* and `&&` for *AND*. **Only one type of logical operator is allowed, which means EITHER `||` OR `&&` can be used for a single directive type, not both.**
```yaml 
triggers:
# ALLOWED: if the branch is any of master, develop, or release.*, then the stage will run
- \branch master || develop || release\/.*
# ALLOWED: if both schema_changed and trigger_build are somewhere 
#  in the commit messages for this push, then the stage will execute 
- \text schema_changed && trigger_build
# NOT ALLOWED: this will just fail, as multiple operators are not supported  
- \filepath src/main/java && src/test/java || src/main/resources 
```

#### Combining types 

Multiple types can be combined to create custom trigger conditons, they just must also use only one type of operator. These **do not** use the same operator tokens as the delinations between single directive types. Logically combining different types will use `and`/`or`. **Again, each triggers list item may contain EITHER `and` OR `or`, not both.**

**Examples:**  
Run a stage if the active branch is either `master` or `release` and one of the commit messages contains `schema_changed` and `trigger_stage`:
```yaml
triggers:
- \branch master||release and \text schema_changed && trigger_stage
```

Run a stage if active branch is either `master` or `develop`, the database sql was changed in `resources/`, and one of the commit messages contains `schema_changed`:
```yaml
triggers:
- \branch master||develop and \text schema_changed and \filepath resources
```



## Non-docker builds 

Some builds can't run in a docker container, because some giant corporations are a controlling bunch and don't want to make your life easier and less stateful. 

In this most unfortunate of cases, you can use nodes that are tagged by using the `machineTag` field in the `ocelot.yml` instead of the `image` field. If you do this, the build will only be executed on a werker node that is running with that tag. 

For example: 

```yaml
machineTag: ios
buildTool: xcode
branches:
  - ALL
stages:
  - name: build
    script:
      - UNITY_VERSION= 
      - COMMIT_NUMBER=$(git rev-list HEAD | wc -l | xargs)
      - VERSION=$(git describe --tags --long)
      -  |
        /Applications/Unity$UNITY_VERSION/Unity.app/Contents/MacOS/Unity \
        -quit -batchmode -nolog -logFile -nographics -projectPath ${WORKSPACE} \
        -buildTarget ios \
        -targetPath ${WORKSPACE}/OceanSnapper \
        -executeMethod BuildTools.Build.iOSBuild \
        -bundleVersion ${VERSION} \
        -bundleVersionCode ${COMMIT_NUMBER} \
        -hockeyAppId yyyy \
        -hockeyAppSecret xxxxx \
        -hockeyAppPackage com.whyapple.zzzz \
        -development \
        -exportMethod enterprise \
        -provisioningProfile "dumb profile"
  - name: build ios
    script:
      - cd ./OceanSnapper
      - ./xcode.command qqqq user
``` 

The repository with this `ocelot.yml` file will only run on a machine tagged with `ios`

## Skipping builds 

Some commits you may not want to trigger a build. If this is the case, include either `[skip ci]` or `[ci skip]` in your commit message. It will signal to ocelot that this push / commit is not worth building. 

## Binary Downloads 

Ocelot will automatically download *certain* binaries for you if it detects that your scripts in your stages call it.  
The currently supported binary downloads are:
 - `mc` (the minio client)
 - `kubectl`
 - `helm`

## Auto Login 

A few supported credentials that are attached to your VCS account will automatically log in on your behalf:
 - docker's `config.json` will be populated with all docker credentials
 - nexus credentials will be written to the `~/.m2` directory and can be referenced 
 - minio credentials will be rendered to `~/.mc` with the host names keyed by the identifier provided
