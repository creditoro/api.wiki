REST API for [Creditoro](https://api.creditoro.nymann.dev), a semester project at SDU.

## Using the above web page
Each route has its own 'menu' where the endpoints can be tested, as seen in this picture where the [users](https://gyazo.com/17c56fe9fe8b0cd5766e5587a8c79aa5) route is shown.
These endpoints can be tested, as seen [here](https://gyazo.com/c2f34d5d3720dbeb6d8afba8efd37625), where 'get users' is tested. If the 'try out' button in the upper right corner is pressed, a textfield to write a query is shown. One can either enter a query or simply press the 'execute' button and get the result set, as seen [here](https://gyazo.com/084cd5087e357e1dfa49e33f73c968b0).

This applies to all routes and their underlying endpoints. Each endpoint shows what can be queried, and how the syntax is supposed to be. 

Some of the endpoints need authentication. One can be authenticated by using the 'post-login' endpoint under [users](https://gyazo.com/064db3df4f401223d11ec5f2c44d2fde). The login credentials are _**string@string.dk**_ as email and _**string**_ as password, as seen on this [picture](https://gyazo.com/5b9464ac24b4928ec901d602e5a2dc2d). After pressing execute, the response body and response header are shown. Here, one needs to copy the [token](https://gyazo.com/5a17abe8dcc20d7ce251e252526feec1) from the response header, and scroll up to the top of the web page. Here an ['authorize'](https://gyazo.com/9ee802895fff60614ee6f61ef52e09cf) button is visible at the upper right corner. The token needs to be pasted into the value text field, as shown [here](https://gyazo.com/0909e5959bcde3a7f58567b0c1337997). Once the 'authorize' button is pressed, one is [authorized](https://gyazo.com/0e497aeb5f7eeeb540a753f89fe7c3af) and can now test all endpoints and their functionality.

### Documentation
Documentation can be found at
[readthedocs](https://creditoro-api.readthedocs.io/en/latest/).


## Running in production
The suggested way to run the API in production is via [Docker](https://docker.com). 
You can find the newest build Docker image at
[DockerHub](https://hub.docker.com/u/creditoro).

An example configuration can be seen in 
[example/docker-compose.yml](example/docker-compose.yml).
Remember to change configuration settings in [db.env](example/db.env).

#### First time setup
- Configure your `docker-compose.yml` file and your `.env` files as 
stated above.
- Run `./upgrade.sh`

#### Upgrading to a newer version
- Run `./upgrade.sh`

## Running locally
For local development, you have the option to run in the same way as 
production, or the following:

#### First time setup
Configure [dev-setup.sh](dev-setup.sh) to your liking, and setup a 
PostgreSQL database using the credentials specified that you have just 
configured. When the database is created, run the following commands:
- `source dev-setup.sh`
- `flask db upgrade`
- `flask run`

##### Upgrading to a newer version
- Run `flask db upgrade` (if any db changes)
- Run `flask run`