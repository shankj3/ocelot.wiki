# Setting up a Development Environment

The recommended development environment for ocelot is inside of a Vagrant box. To set up a development environment:

## Clone the Ocelot codebase

The first step is cloning the ocelot codebase, which requires git be installed on your host system.

```
$ git clone git@github.com:level11consulting/ocelot.git
Cloning into 'ocelot'...
Enter passphrase for key '/Users/evancramer/.ssh/id_ed25519':
remote: Enumerating objects: 15245, done.
remote: Total 15245 (delta 0), reused 0 (delta 0), pack-reused 15245
Receiving objects: 100% (15245/15245), 10.07 MiB | 12.43 MiB/s, done.
Resolving deltas: 100% (10454/10454), done.
$ 
```

## Install Vagrant and Virtualbox

Install Vagrant and Virtualbox on your host system via the usual means.

See the [**Virtualbox site**](https://www.virtualbox.org/manual/ch03.html) for details on installation.

Similarly Vagrant has directions for installation on [their site](https://www.vagrantup.com/docs/installation/).

## Deploy the Vagrant instance with `vagrant up`

Change directory into the `deploy` directory inside of your clone of ocelot source code and run `vagrant up`

```
$ cd ocelot/deploy/
$ vagrant up
Bringing machine 'infra' up with 'virtualbox' provider...
Bringing machine 'ocelot' up with 'virtualbox' provider...
==> infra: Importing base box 'ubuntu/bionic64'...
==> infra: Matching MAC address for NAT networking...
==> infra: Checking if box 'ubuntu/bionic64' is up to date...
==> infra: A newer version of the box 'ubuntu/bionic64' for provider 'virtualbox' is
==> infra: available! You currently have version '20181206.0.0'. The latest is version
==> infra: '20181214.0.0'. Run `vagrant box update` to update.
==> infra: Setting the name of the VM: infra
*****FURTHER OUTPUT OMITTED*****
TASK [vagrant_ocelot_dev : Register Ocelot services into Consul] ***************
changed: [ocelot] => (item={'name': 'admin', 'port': 10000})
changed: [ocelot] => (item={'name': 'werker', 'port': 9090})
changed: [ocelot] => (item={'name': 'hookhandler', 'port': 8088})

PLAY RECAP *********************************************************************
ocelot                     : ok=23   changed=21   unreachable=0    failed=0
```

This will bring up the two Vagrant boxes that make up the local development environment of ocelot. The first box is where ocelot will run, named, helpfully, `ocelot` and the second, named `infra` contains dockerized Consul, Vault, postgres, and NSQ.

## Log into Consul and set secrets engine to use kv backend

Once your vagrant boxes have finished deploying, you must log in to Consul and set Vault to use a KV store backend for the secrets engine, as the dynamic databse secrets engine is currently broken.

You can do this by visiting http://192.168.56.78:8500/ui/dc1/kv/config/ocelot/postgres/vault/secretsengine/edit in your host system's browser, and change `postgres` to `kv`.

## Start server processes

Now you can log into your ocelot vagrant box, and start up the ocelot server processes.

To attach to the ocelot vagrant box, from the `deploy` directory run:

```
$ vagrant ssh
Welcome to Ubuntu 18.04.1 LTS (GNU/Linux 4.15.0-42-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Dec 20 22:55:46 UTC 2018

  System load:  0.0               Users logged in:        0
  Usage of /:   48.2% of 9.63GB   IP address for enp0s3:  10.0.2.15
  Memory usage: 14%               IP address for enp0s8:  192.168.12.34
  Swap usage:   0%                IP address for docker0: 172.17.0.1
  Processes:    98


  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

18 packages can be updated.
11 updates are security updates.


Last login: Thu Dec 20 22:41:19 2018 from 10.0.2.2
vagrant@ocelot:~$
```

Once you're logged in, you should start a terminal multiplexer of some kind, and spawn your server processes.

```
vagrant@ocelot:~$ screen -S ocelot
```

Create 3 screen windows and in them run

`vagrant@ocelot:~$ admin --hookhandler-url-base $ADMIN_HOST`
`vagrant@ocelot:~$ hookhandler`
`vagrant@ocelot:~$ werker`

Now ocelot should respond to requests!

## Register your VCS creds

Before we can test if ocelot is up and responding correctly, we have to give it some version control credentials.

Registration of VCS credentials can be found [here](https://github.com/shankj3/ocelot/wiki/client#initial-configuration).

## Install Ocelot client on your host system

In a development environment, you probably want to compile a version of the ocelot cli tool from source, so that it matches up with whatever version of the server you've just deployed. This can be done from inside the vagrant box!

```
vagrant@ocelot:~$ cd go/src/github.com/level11consulting/ocelot/
vagrant@ocelot:~/go/src/github.com/level11consulting/ocelot$ make proto
go generate ./models/...

**********OUTPUT OMITTED**********

2018/12/21 20:27:55 file "pb/commonevententities.pb.go" is injected with custom tags    
vagrant@ocelot:~/go/src/github.com/level11consulting/ocelot$ export VERSION=`git log -n 1 | head -n 1 | cut -d ' ' -f 2`; echo $VERSION
fba713c6dc4d205d4ef2c6f1dcb5acee318d4766
vagrant@ocelot:~/go/src/github.com/level11consulting/ocelot$ make mac-client
mkdir -p pkg/darwin_amd64/
building mac client
env GOOS=darwin GOARCH=amd64 go build  -ldflags '-X github.com/level11consulting/ocelot/version.GitCommit=fba713c+CHANGES -X github.com/level11consulting/ocelot/version.GitDescribe=v0.8.0-70-gfba713c' -tags '' -o pkg/darwin_amd64/ocelot  cmd/ocelot/main.go
cd pkg/darwin_amd64; zip -r ocelot_fba713c6dc4d205d4ef2c6f1dcb5acee318d4766.zip ./ocelot; rm ocelot; cd -
  adding: ocelot (deflated 55%)
/home/vagrant/go/src/github.com/level11consulting/ocelot
vagrant@ocelot:~/go/src/github.com/level11consulting/ocelot$
```

Replace `mac-client` with `linux-client` or `windows-client` depending on your host system OS.

The CLI binary executable will be dropped into the `pkg` directory inside your checkout of the ocelot source code.

Then you can copy the compressed .zip archive to your host system and install it based on directions [here](https://github.com/shankj3/ocelot/wiki/client#installation).

## Test that ocelot can run builds

The final step is to make sure that Ocelot can run a build. A very simple build is easy, and the example below will just echo `Hello, World!`.

Generate an OAuth2 through Bitbucket to allow access to your repositories as detailed [here](https://github.com/shankj3/ocelot/wiki/client#initial-configuration). TODO: Create directions for Github as well.

Inside of your test repository, run:

```
$ ocelot init
Successfully rendered an ocelot.yml file in the current directory
/Users/evancramer/git/my-test-repo/ocelot.yml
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

Then edit your ocelot file to add an `echo` to your Test stage:

```
$ cat ocelot.yml
image:
buildTool:
branches:
  - master
env: []
stages:
  - name: "Test"
    trigger:
      branches: []
    script:
        - echo "Hello, World!"
    env: []
```

Add, commit, and push your `ocelot.yml` file to your repositiory.

Then in the directory you can run `ocelot watch` and then `ocelot build`.

```
$ ocelot watch
Flag -acct-repo was not set, detecting account and repository using git commands
Detected <account>/<repo> of eccramer/ecramer-ocelot-test
Flag -vcs-type not set, detecting from git origin url
Detected vcs type of BITBUCKET
now watching ecramer-ocelot-test! go on, make a commit and try `ocelot status`
$ ocelot build --branch master
no -hash flag passed, using detected hash 63c2b240ce935240854c4e6b4d6bcd94ec3874d7
Flag -acct-repo was not set, detecting account and repository using git commands
Detected <account>/<repo> of eccramer/ecramer-ocelot-test
Flag -vcs-type not set, detecting from git origin url
Detected vcs type of BITBUCKET
Searching for VCS creds belonging to eccramer/ecramer-ocelot-test...
Successfully found VCS credentials belonging to eccramer/ecramer-ocelot-test ✓
Validating VCS Credentials...
Successfully used VCS Credentials to obtain a token ✓
There are no previous builds starting with hash 63c2b240ce935240854c4e6b4d6bcd94ec3874d7...
Building with given hash 63c2b240ce935240854c4e6b4d6bcd94ec3874d7 and branch master
Retrieving ocelot.yml for eccramer/ecramer-ocelot-test...
Successfully retrieved ocelot.yml for eccramer/ecramer-ocelot-test ✓
Validating and queuing build data for eccramer/ecramer-ocelot-test...
Build started for 63c2b240ce935240854c4e6b4d6bcd94ec3874d7 belonging to eccramer/ecramer-ocelot-test ✓
$ ocelot summary
Flag -acct-repo was not set, detecting account and repository using git commands
Detected <account>/<repo> of eccramer/ecramer-ocelot-test

+----------+---------------------+----------------+---------------------+--------+--------+------------------------------------------+
| BUILD ID |        REPO         | BUILD DURATION |     START TIME      | RESULT | BRANCH |                   HASH                   |
+----------+---------------------+----------------+---------------------+--------+--------+------------------------------------------+
| 1        | ecramer-ocelot-test | 0 seconds      | Wed Dec 26 12:46:37 | PASS   | master | 63c2b240ce935240854c4e6b4d6bcd94ec3874d7 |
+----------+---------------------+----------------+---------------------+--------+--------+------------------------------------------+
```

As you can see from the output of `ocelot summary`, the build succeeded. You can see the ouput of the test with:

```
$ ocelot logs
**********OUTPUT OMITTED*********
PREFLIGHT | remote: Total 12 (delta 3), reused 0 (delta 0)
Unpacking objects: 100%!((MISSING)12/12), done./12)
PREFLIGHT | cloned repo to //.ocelot/2725370c1f6438f30dac394b73a5ae624e8bc966
PREFLIGHT | Note: checking out '2725370c1f6438f30dac394b73a5ae624e8bc966'.
PREFLIGHT |
PREFLIGHT | You are in 'detached HEAD' state. You can look around, make experimental
PREFLIGHT | changes and commit them, and you can discard any commits you make in this
PREFLIGHT | state without impacting any branches by performing another checkout.
PREFLIGHT |
PREFLIGHT | If you want to create a new branch to retain commits you create, you may
PREFLIGHT | do so (now or later) by using -b with the checkout command again. Example:
PREFLIGHT |
PREFLIGHT |   git checkout -b <new-branch-name>
PREFLIGHT |
PREFLIGHT | HEAD is now at 2725370 changing commit message
PREFLIGHT | Finished with downloading source code
TEST | Hello, World!
```
