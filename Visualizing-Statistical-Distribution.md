Statistical distribution visualizer is a Python script to plot the following statistical distributions and transitions from the generated transaction graph. 
- Number of transactions for each step
- Account degree distribution
- Weakly connected component size distribution
- Clustering coefficient transition
- Diameter and average path length
- Number of total alert patterns


# Requirements
- [matplotlib](https://matplotlib.org/) version 2.2.3
- [powerlaw](https://github.com/jeffalstott/powerlaw)

# How to use
```bash
python3 scripts/visualize/plot_distributions.py [ConfJSON]
```
- `ConfJSON`: Configuration JSON file


Example:
```bash
python3 scripts/visualize/plot_distributions.py paramFiles/10K/conf.json
```


# Results
After running this script, the following image files can be found at `outputs/[SimulationName]` directory.
See [here](https://github.com/IBM/AMLSim/wiki/Data-Set#statistical-distributions) for more examples.

|Description|Output Image|
| ---- | ---- |
| `alert.png` <br> Number of total alert patterns for each AML typology. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/alert.png" width="320px" alt="alert_dist"> |
| `alert_dist.png` <br> Number of accounts and transactions, initial transaction amount and transaction period for each alert. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/alert_dist.png" width="320px" alt="alert_dist"> |
| `cc.png` <br> Clustering coefficient transition of the transaction graph. The x-axis indicates the simulation step, and the y-axis indicates the clustering coefficient at the step. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/cc.png" width="320px" alt="cc"> |
| `count.png` <br> Number of transactions for each step. The x-axis indicates the simulation step, and the y-axis indicates the number of transactions at the step (log-scale). The blue line is the normal transactions, and the red line is the SAR transactions. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/count.png" width="320px" alt="count"> |
| `deg.png` <br> Account degree (number of transactions) distribution (log-log scale). The x-axis indicates the degree of accounts and the y-axis indicates the number of transactions. The value `alpha` is the parameter of scale-free distribution. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/deg.png" width="320px" alt="deg"> |
| `wcc.png` <br> Weakly connected component (WCC) size distribution (log-log scale). The x-axis indicates the WCC size and the y-axis indicates the number of the WCCs. | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/wcc.png" width="320px" alt="wcc"> |
| `diameter.png` <br> Diameter and average path length of the transaction graph. The x-axis indicates the simulation step, and the y-axis indicates the diameter (red line) or average path length (blue line). | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/diameter.png" width="320px" alt="diameter"> |

Users can verify the attribute of alerts by comparing the image of alert attribute distributions (`alert_dist.png`) the content of the alert parameter CSV file (`alertPatterns.csv`) they edit.

|Alert Attribute Image <br> `alert_dist.png`|Alert Parameter CSV <br> `alertPatterns.csv`|
| ---- | ---- |
| <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/alert_dist.png" width="240px" alt="alert_dist.png"> | <img src="https://github.com/IBM/AMLSim/wiki/images/visualize/alertPatterns.png" width="480px" alt="alertPatterns.csv"> |


