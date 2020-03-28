### Overview
The server uses [pm2](https://pm2.keymetrics.io/) to make it a 24/7 server rather than one that has to be manually started.

### How to Open Server in Terminal
1. Launch PuTTY
2. Login to session
3. Type `cd /shared/pill-pal-server`

### Viewing Server at Domain
Visit https://pillpal-app.de/ to view the server at the domain. Note that it will be based on whatever branch you have currently checked out. So if on master branch, it will have an output that may differ when you view the webpage after checking out a different branch via PuTTY.

### Common Server Commands
* `npm install` // may be necessary after executing `git pull`
* `pm2 list` // list servers that are currently running
* `pm2 restart pillpal` // restarts the server
* `pm2 monitor pillpal` // monitor the server
* `pm2 start src/server.js --name pillpal --watch` // start server
* `pm2 delete pillpal` // delete server