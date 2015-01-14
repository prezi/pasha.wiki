#Requirements
 * [Node] (#node)
 * [Redis](#redis)
 * [Configuring Pasha](#configuration)
 * [pasha.cfg example](#pashacfg-example)

## Node
Hubot (and thus Pasha) is a Coffeescript application (which at the end of the day gets compiled to Javascript) that runs in the Node.js Javascript engine.
On a Mac it should be as easy as
```
brew install node
```

If you use other system, then you can check the [node repo for an installation guide](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager).
## Node Modules
Pasha has a package.json file in it's root directory. This contains the list of Node packages that are required to run it locally.
After checking out the project from Git you can install the required npm packages by issuing the following command in Pasha's root directory
```
npm install
```
## Redis
You will need redis for Pasha's brain (the in-memory storage). Although Hubot is capable of running without a redis server listening (on the default port 6379) in production it uses redis, so you will get a behavior that is more close to the production env if you install redis.
On a Mac it should be as easy as
```
brew install redis
```

(this installs redis-2.6.16)

To run redis just type
```
redis-server
```

in a terminal window. Please note that you need to have redis-server running in a terminal while in another one you are running Pasha. Of course you can run redis-server in the background as a daemon.

You can also check the [Redis Quick Start](http://redis.io/topics/quickstart) for more information about the installation and configuration

## Configuration
In the configuration file, you need to specify the credentials of the IM software and in which room is Pasha is going to listen as well as hostnames of the services you will use and the authentication. 

Pasha tries to load a configuration file from ```/etc/prezi/pasha/pasha.cfg``` to load credentials and be able to connect to HipChat and other services that need authentication.

## pasha.cfg example
    BOT_NAME=pasha
    HUBOT_HIPCHAT_JID=somenumbers@chat.hipchat.com
    HUBOT_HIPCHAT_PASSWORD=putTheHipchatPassHere
    HUBOT_HIPCHAT_ROOMS=roomID@conf.hipchat.com

    HIPCHAT_API_TOKEN=somekey
    HIPCHAT_RELAY_ROOMS=botroom1,botroom2

    HANGOUT_URL=https://plus.google.com/hangouts/......

    HTTP_BASIC_AUTH_USER=changelogUser
    HTTP_BASIC_AUTH_PASSWORD=changelogAuthPassword
    
    PASHA_EMAIL_ADDRESS=pasha@company.com
    OUTAGE_EMAIL_ADDRESS=outage@company.com

    PAGERDUTY_SERVICE_API_KEY=Some_PD_Api_Key
    CHANGELOG_HOST_NAME=changelog.company.com
    PAGERDUTY_HOST_NAME=company.pagerduty.com
    PROVISION_HOST_NAME=provision.company.com
    PRIO1_PLAYBOOK_HREF=http://company.com/prio1-playbook
    PRIO1_MONITORED_WEBSITE=company.com
    DASHBOARD_ACCESS_CONTROL_ALLOW_ORIGIN=https://dashboard.company.com/prio1