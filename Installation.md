## Prerequisites

Install the following dependencies:
* [python 3.10 or higher](https://www.python.org/downloads/)
* [docker 20.10 or higher](https://docs.docker.com/get-docker/)
* [docker-compose v1.28](https://docs.docker.com/compose/install/)

## Setup
1. Create docker network bridge: 
```docker network create -d bridge fuse```

2. Create docker volume for staged CellFie inputs: 
```docker volume create --opt type=none --opt o=bind --opt device=/path/to/fuse-tool-cellfie/CellFie/input cellfie-input-data. For example, docker volume create --opt type=none --opt o=bind --opt device=/Users/john-doe/ImmCellFIE/fuse-tool-cellfie/CellFie/input cellfie-input-data```

Note: `/path/to/fuse-tool-cellfie` should be replaced by the path to the `fuse-tool-cellfie` dir.

Further instructions on installing and troubleshooting can be found [here](https://github.com/RENCI/fuse-agent/wiki).