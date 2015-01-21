### Building a new machine

Install NodeJS, NPM & MongoDB:

```sh
$ sudo apt-get update
$ sudo apt-get install git libcap2-bin mongodb nodejs npm
```

Allow NodeJS to run scripts on low ports without requiring sudo:

```sh
$ sudo setcap cap_net_bind_service=+ep /usr/bin/node
```

Install `pm2`:

```sh
$ sudo npm install -g pm2
```

Finally, run it:

```sh
$ git clone https://github.com/basicallydan/projectx && cd projectx
$ npm start
```