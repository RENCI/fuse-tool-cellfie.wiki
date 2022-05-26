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

   * For example, 
     ```
     docker volume create --opt type=none --opt o=bind --opt device=/Users/john-doe/ImmCellFIE/fuse-tool-cellfie/CellFie/input cellfie-input-data
     ```

   * Note: `/path/to/fuse-tool-cellfie` should be replaced by the path to the `fuse-tool-cellfie` dir.

   * Check if the docker volume has mounted correctly:
     ```
     docker run --rm -i -v=cellfie-input-data:/tmp/myvolume busybox find /tmp/myvolume -type f - maxdepth 4
     ```
     Expected output:
     ```
     /tmp/myvolume/CONSENSUS_TASKS.xls
     /tmp/myvolume/CONSENSUS_TASKS_210tasks.xls
     /tmp/myvolume/List_GenesInModels.xlsx
     /tmp/myvolume/MT_iCHOv1_final.mat
     /tmp/myvolume/MT_iHsa.mat
     /tmp/myvolume/MT_iMM1415.mat
     /tmp/myvolume/MT_iRno.mat
     /tmp/myvolume/MT_recon_2_2_entrez.mat
     /tmp/myvolume/cellfieout.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_iCHOv1_final.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_iHsa.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_iMM1415.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_iRno.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_inesMouseModel.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_quek14.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_recon_1.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_recon_2.mat
     /tmp/myvolume/essentialRxns/essRxns_210version/essentialRxnsbyTask210_MT_recon_2_2.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_Cho_gem.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_iCHOv1_final.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_iHsa.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_iMM1415.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_iRno.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_inesMouseModel.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_quek14.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_recon_1.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_recon_2.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_recon_2_2.mat
     /tmp/myvolume/essentialRxns/essentialRxnsbyTask_MT_recon_2_2_entrez.mat
     /tmp/myvolume/inactive_reactions.csv
     /tmp/myvolume/parsedGPR/parsedGPR_MT_iCHOv1_final.mat
     /tmp/myvolume/parsedGPR/parsedGPR_MT_iHsa.mat
     /tmp/myvolume/parsedGPR/parsedGPR_MT_iMM1415.mat
     /tmp/myvolume/parsedGPR/parsedGPR_MT_iRno.mat
     /tmp/myvolume/parsedGPR/parsedGPR_MT_recon_2_2_entrez.mat
     /tmp/myvolume/parsedGPR/test
     /tmp/myvolume/taskStructure.mat
     /tmp/myvolume/taskStructure210tasks.mat
     ```




3. Copy `sample.env` to `.env`.
   1. `API_PORT`: Pick a unique port number to avoid errors due to collisions of different tools.
   2. `LOG_LEVEL`: The value of this [parameter](https://docs.python.org/3/howto/logging.html#logging-basic-tutorial) can be set to `DEBUG`, `INFO`, `WARNING`, or `ERROR`.


Further instructions on installing and troubleshooting can be found [here](https://github.com/RENCI/fuse-agent/wiki).

Next: [Deployment](https://github.com/RENCI/fuse-tool-cellfie/wiki/Deployment)