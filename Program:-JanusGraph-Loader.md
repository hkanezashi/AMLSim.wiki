JanusGraph loader is a Groovy script to load a generated transaction graph to [JanusGraph](https://janusgraph.org/). 

# Workflow
1. Launch JanusGraph
1. Load an account list CSV file
1. Load an transaction list CSV file


# How to use

1. [Download](https://github.com/JanusGraph/janusgraph/releases/) and launch JanusGraph
    ```bash
    unzip /path/to/janusgraph-x.y.z-hadoop2.zip
    cd /path/to/janusgraph-x.y.z-hadoop2/
    ./bin/janusgraph.sh start
    ```
1. Put the generated account list `accounts.csv` and transaction list `tx.csv` files with the [Transaction Log Converter](https://github.com/hkanezashi/AMLSim/wiki/Program:-Transaction-Log-Converter) at the `output` directory. 
    ```bash
    cp /path/to/sample/1K/*.csv outputs/
    ```
1. Launch Groovy script to load transaction graph edge list and case account file list.
    ```bash
    cd /path/to/AMLSim
    /path/to/janusgraph-x.y.z-hadoop2/bin/gremlin.sh scripts/janusgraph/load_transaction_janusgraph.groovy
    ```


