# how jessi checks for health status 


## make build go
I frequently build the test repo [https://bitbucket.org/jessishank/mytestocy/src/master/](https://bitbucket.org/jessishank/mytestocy/src/master/) to make sure that everything is working the way it should 


## ssh to werker node 
I ssh onto some of the werker nodes and check their logs because i'm not yet comfortable with elasticsearch.. but the logs are there. werker logs are under `fluent-logstash-*`, and the rest are under `l11-metaverse-*`.  
while i'm on one i also run `consul kv get -recurse ci/` where i can see all of the build runtime data. If a werker doesn't shut down properly, it won't un-register itself, so there may be duplicates, like such:  

```bash
ci/werker_location/3b1ca09c-b8e0-4ae8-b6aa-7abe022df5a0/tags:
ci/werker_location/3b1ca09c-b8e0-4ae8-b6aa-7abe022df5a0/werker_grpc_port:9099
ci/werker_location/3b1ca09c-b8e0-4ae8-b6aa-7abe022df5a0/werker_ip:10.111.0.115 # <- woops
ci/werker_location/3b1ca09c-b8e0-4ae8-b6aa-7abe022df5a0/werker_ws_port:9090
ci/werker_location/71aa0062-3ef3-4d31-80a5-db5ccb4595a0/tags:
ci/werker_location/71aa0062-3ef3-4d31-80a5-db5ccb4595a0/werker_grpc_port:9099
ci/werker_location/71aa0062-3ef3-4d31-80a5-db5ccb4595a0/werker_ip:10.111.0.116 # <- woops
ci/werker_location/71aa0062-3ef3-4d31-80a5-db5ccb4595a0/werker_ws_port:9090
ci/werker_location/85d1a35d-dfd4-469b-be8b-d4c0a3febe6d/tags:
ci/werker_location/85d1a35d-dfd4-469b-be8b-d4c0a3febe6d/werker_grpc_port:9099
ci/werker_location/85d1a35d-dfd4-469b-be8b-d4c0a3febe6d/werker_ip:10.111.0.115
ci/werker_location/85d1a35d-dfd4-469b-be8b-d4c0a3febe6d/werker_ws_port:9090
ci/werker_location/a896611e-f371-424e-b1ff-69fb9e923fbf/tags:
ci/werker_location/a896611e-f371-424e-b1ff-69fb9e923fbf/werker_grpc_port:9099
ci/werker_location/a896611e-f371-424e-b1ff-69fb9e923fbf/werker_ip:10.111.0.116
ci/werker_location/a896611e-f371-424e-b1ff-69fb9e923fbf/werker_ws_port:9090
ci/werker_location/a9f4e279-dee9-408d-a5ff-462a94047cb6/tags:
```

I grep the logs to see what the werker's most recent uuid is then i delete the rest. or if i'm annoyed by all of it i just wipe it all out and redeploy all the werkers. 

All of this is really just the worst. I have [this issue](https://github.com/shankj3/ocelot/issues/38) regarding it.

## l11 specific

I am pretty much always checking the `#ad-ci` channel. I'll open up the builds to get a jump on if it is a ocelot problem, which it usually isn't. But it always comes in handy because usually someone is going to come to you and say "hrmmmgm ocelot no werk" and you can be like no dude you just don't know how to build w/ docker, lemme teach you. 

## the database

If something goes wrong, the biggest indicator is that a build is stuck in running state. You will see that both in the consul runtime kv store, and in the database. 

```sql
SELECT * from build_summary where status=2;
```

Run the above command then see if the build time is a reasonable number in that it is still building. If not, it means something went wrong. I usually either delete the entry or modify it, which I hate doing. So any ideas on how to fix this are much wanted. 


## poller 

poller runs as two components, and the one that's a pain in the ass is the one that runs as a cron job. the reason its annoying is all logs for changecheck are logged as cron logs, and therefore in `/var/spool/mail/root` in the poller container. So when something is wrong with poller, and shit isn't queueing, you have to *go into the container* and cat/tail/grep/wtf-ever that file. it's super lame.  

the changecheck code *could* be run as a component of the normal poller service and therefore be way easier to log, but that would mean adding in all the cron timing logic ourselves, and that wasn't something I was willing to do at the time. it probably could be fine with go channels, blocking and `*time.Ticker`, but I haven't thought it all the way through yet.
