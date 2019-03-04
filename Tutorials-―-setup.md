## Requirements
### Software
It should run on most operating systems that are capable of running Node.js, but the following have been tested:
* Windows 10
* Debian 9 (GNU/Linux)

You will need [Node.js](https://nodejs.org/) and the [yarn](https://yarnpkg.com/) package manager.
 
### Hardware
These are ballpark figures, but a recommended minimum would be the following (for a dedicated / virtual server):
* 1 vCPU
* 1GB RAM
* 1GB storage
* High bandwidth network (preferably gigabit)

This will support up to 100 marbles on a decent sized map.

The minimum price droplet on [DigitalOcean](https://www.digitalocean.com/) suffices, but more CPU and RAM are welcome for larger maps & playercounts.

## Download & run the project
Start off by downloading or cloning this repository to any location on your device.

Before you can run the project, you must first download any dependencies using the following command
`yarn`. This will automatically download and install any required dependencies. If you receive any errors during this step, please refer to the module that fails to install. (`better-sqlite3` will likely fail if you are installing it on Windows, [troubleshooting steps can be found here](https://github.com/JoshuaWise/better-sqlite3/blob/v5.0.1/docs/troubleshooting.md))

### Configuration files
You must also set up configuration files. The project comes with examples that you must copy over and remove the _example_-part of the filename from e.g. `config.example.js` becomes `config.js`.
You must do so in the following locations:  
* `\`  
* `\public`

Most variables are self explanatory.
```
NOTE: Not all variables are currently used.
```
### Running the project
If you have followed all steps above, you should be ready to start the application! Start it using the following command: `yarn start` or `node web-marbles.js` if you prefer. This will launch a web server on port `3004` (unless you have changed this in the config file) which you can reach at `localhost:3004` in the web browser of your liking.

## Additional configuration
### nginx
To make sure websockets work when using [nginx](https://www.nginx.com/), add the following to your `location /` section:
```
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_set_header Host $host;
```

For production, here's an example of the entire configuration file used by me:
```
server {
	listen 80;
	client_max_body_size 64M;
	server_name _;
	access_log /var/log/nginx/domain1.access.log;
	location / {
		if ($http_upgrade = "websocket") {
			proxy_pass http://127.0.0.1:3014;
		}

		if ($http_upgrade != "websocket") {
			proxy_pass http://127.0.0.1:3004;
		}
		proxy_http_version 1.1;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection "upgrade";
		proxy_set_header Host $host;
	}
}
```