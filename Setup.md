## Prerequisites

Install the following dependencies:
* [python 3.10 or higher](https://www.python.org/downloads/)
* [docker 20.10 or higher](https://docs.docker.com/get-docker/)
* [docker-compose v1.28](https://docs.docker.com/compose/install/)

## Setup
1. Create docker network bridge: 
```
docker network create -d bridge fuse
```

2. Create docker volume for staged CellFie inputs: 
```
docker volume create --opt type=none --opt o=bind --opt device=/path/to/fuse-tool-cellfie/CellFie/input cellfie-input-data. 
```
For example, 
```
docker volume create --opt type=none --opt o=bind --opt device=/Users/john-doe/ImmCellFIE/fuse-tool-cellfie/CellFie/input cellfie-input-data
```

   Note: `/path/to/fuse-tool-cellfie` should be replaced by the path to the `fuse-tool-cellfie` dir.

3. Copy `sample.env` to `.env`.
   1. `API_PORT`: Pick a unique port number to avoid errors due to collisions of different tools.
   2. `LOG_LEVEL`: The value of this [parameter](https://docs.python.org/3/howto/logging.html#logging-basic-tutorial) can be set to `DEBUG`, `INFO`, `WARNING`, or `ERROR`.


Further instructions on installing and troubleshooting can be found [here](https://github.com/RENCI/fuse-agent/wiki).

Next: [Running](https://github.com/RENCI/fuse-tool-cellfie/wiki/Running)