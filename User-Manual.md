REST API for [Creditoro](https://api.creditoro.nymann.dev), a semester project at SDU.

## Using the above web page
Each route has its own 'menu' where the endpoints can be tested, as seen on this picture where the [users](https://gyazo.com/17c56fe9fe8b0cd5766e5587a8c79aa5) route is shown.
These endpoints can be tested, as seen [here](https://gyazo.com/c2f34d5d3720dbeb6d8afba8efd37625), where get users is tested. If the 'try out' button in the upper right corner is pressed, the possibility to write a query is shown. One can either enter a query or simply press the 'execute' and get the result set, as seen [here](https://gyazo.com/084cd5087e357e1dfa49e33f73c968b0).

This applies for all routes and their underlying endpoints. Each endpoint tells what can be queried, and how the syntax is supposed to be. 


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
configured. When the database is created, do the following:
- `source dev-setup.sh`
- `flask db upgrade`
- `flask run`

##### Upgrading to a newer version
- Run `flask db upgrade` (if any db changes)
- Run `flask run`