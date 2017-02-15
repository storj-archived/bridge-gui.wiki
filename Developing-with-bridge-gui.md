## Set up Bridge-GUI Dev Environment

### Create Folders and Clone

Create a folder to hold all the repos you'll be working with:

```sh
$ mkdir storj-vagrant
$ cd storj-vagrant
```

Then clone all repos:

```sh
$ git clone https://github.com/storj/billing.git && git clone https://github.com/storj/bridge.git && git clone https://github.com/storj/bridge-gui.git && git clone https://github.com/storj/service-storage-models.git && git clone https://github.com/storj/core && git clone https://github.com/storj/mongodb-adapter && git clone https://github.com/storj/service-mailer.git && git clone https://github.com/storj/service-error-types.git && git clone https://github.com/storj/service-middleware.git
```

Go into `bridge-gui` and copy over `package.box`

```sh
$ cd bridge-gui
$ cp ~/path/to/package.box .
$ vagrant up
```

After it builds:

```sh
$ vagrant ssh
```

Inside vagrant environment, run un-tar command:

```sh
$ echo -n {billing,bridge,bridge-gui,service-storage-models,core,mongodb-adapter} | xargs -d ' ' -I arg tar -xvf arg.tar arg/node_modules
```

When it's done un-tarring, update `./start_everything.sh`

```sh
#!/bin/bash
export cwd=$(dirname $(readlink -f $0))

# Shared
export NODE_ENV=development
export MONGO_URL=localhost:27017/bridge
export MONGO_USERNAME=''
export MONGO_PASSWORD=''

# Bridge
## in ~/.storj-bridge/config/development

# Billing
export HOST='0.0.0.0'
export STRIPE_TEST_KEY=''

# Bridge-gui
export APIHOST='172.17.200.10'
export APIPORT='8080'
export APIPROTOCOL='http'
export APOLLO_CLIENT_URL='http://172.17.200.10:3000'

start_mongo () {
  mongod 1>${cwd}/logs/mongo.stdout.log 2>${cwd}/logs/mongo.stderr.log &
}
start_bridge () {
  cd ${cwd}/bridge 1>${cwd}/logs/bridge.stdout.log 2>${cwd}/logs/bridge.stderr.log &
  echo $! > ${cwd}/pids/bridge.pid
}
start_service () {
  name=$1
  echo "Starting $name"
  case $name in 
  mongo)
    start_mongo
    ;;
  bridge)
    start_bridge
    ;;
  *)
    cd ${cwd}/${name} && npm run start-dev \
      1>${cwd}/logs/${name}.stdout.log \
      2>${cwd}/logs/${name}.stderr.log &
    echo $! > ${cwd}/pids/${name}.pid
  esac
}
export -f start_service
export -f start_mongo
export -f start_bridge

if [[ $# -eq 0 ]]
then
  services="mongo bridge bridge-gui billing"
else
  services=$@
fi

echo -n $services | xargs -d ' ' -I arg bash -c 'start_service "$@"' _ arg
```

---

### Handy Scripts for Logs and Start/Stop Everything

Throw into your `~/.bash_profile` and `source ~/.bash_profile` afterwards:

```sh
alias loggui='tail -fn+0 logs/bridge-gui.stdout.log -fn+0 logs/bridge-gui.stderr.log'

alias logbilling='tail -fn+0 logs/billing.stdout.log -fn+0 logs/billing.stderr.log'

alias logbridge='tail -fn+0 logs/bridge.stdout.log -fn+0 logs/bridge.stderr.log'

alias res='./stop_everything.sh && ./start_everything.sh'
```

---

### vagrant ssh

Make sure you're in `~/path/to/storj-vagrant/bridge-gui` when you `$ vagrant ssh`

---

### Troubleshooting

Error:

```sh
==> logs/bridge-gui.stderr.log <==
module.js:471
    throw err;
    ^

Error: Cannot find module '/home/vagrant/bridge-gui/static/dist/webpack-assets.json'
    at Function.Module._resolveFilename (module.js:469:15)
    at Function.Module._load (module.js:417:25)
    at Module.require (module.js:497:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (/home/vagrant/bridge-gui/bin/server.js:13:14)
    at Module._compile (module.js:570:32)
    at Object.Module._extensions..js (module.js:579:10)
    at Module.load (module.js:487:32)
    at tryModuleLoad (module.js:446:12)
    at Function.Module._load (module.js:438:3)
```

Solution:

`npm run build` in `bridge-gui`

---