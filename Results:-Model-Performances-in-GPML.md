
# Example 1: Number of Edges and Density

## Common parameters
- Number of vertices (accounts): 27,770
- Alert patterns: 100 triangles as fraud patterns and 1000 fan-in/out patterns with 5 vertices as false alerts

## GPML Results
- Sparse (56,021 transactions)
  ![density-sparse](images/gpml/1_density/sparse.png "Sparse (56,021 transactions)")

- Medium (96,463 transactions)
  ![density-medium](images/gpml/1_density/medium.png "Medium (96,463 transactions)")

- Dense (160,970 transactions)
  ![density-dense](images/gpml/1_density/dense.png "Dense (160,970 transactions)")

- 239,385 transactions
  ![density-239385](images/gpml/1_density/239385.png "239,385 transactions")

- 276,359 transactions
  ![density-276359](images/gpml/1_density/239385.png "276,359 transactions")


## Findings
In dense transaction networks, the combinations which yield the largest precision is undirected cycle feature, but the recall drops to around 0.2. The best number of edges is around 160K.

# Example 2: Number of Fraud Patterns and False Alerts

## Common parameters:
- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K
- Fraud pattern: Triangle (3-length cycle)
- False alert pattern: Fan-in/out with 5 accounts

## GPML Results
- 50 fraud patterns (500 false alerts)
  ![numalerts-50](images/gpml/2_numalerts/50.png "50 fraud patterns (500 false alerts)")

- 100 fraud patterns (1,000 false alerts)
  ![numalerts-100](images/gpml/2_numalerts/100.png "100 fraud patterns (1,000 false alerts)")

- 200 fraud patterns (2,000 false alerts)
  ![numalerts-200](images/gpml/2_numalerts/200.png "200 fraud patterns (2,000 false alerts)")


## Findings
The recall values are more stable with more fraud patterns (more than 0.8 with 200 fraud patterns). The graph feature combinations of undirected cycles and egonet gain the precision and F1-score.


# Example 3: Size of Fraud patterns (length of cycle patterns)

## Common parameters:
- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K

### 100 fraud patterns and 1,000 false alerts

- Triangle (3-length cycles)
  ![cycle-100-triangle](images/gpml/3_cycle/100-triangle.png "Triangle (3-length cycles)")

- Square (4-length cycles)
  ![cycle-100-square](images/gpml/3_cycle/100-square.png "Square (4-length cycles)")

- Pentagon (5-length cycles)
  ![cycle-100-pentagon](images/gpml/3_cycle/100-pentagon.png "Pentagon (5-length cycles)")


### 200 fraud patterns and 2,000 false alerts

- Triangle
  ![cycle-200-triangle](images/gpml/3_cycle/200-triangle.png "Triangle (3-length cycles)")

- Square
  ![cycle-200-square](images/gpml/3_cycle/200-square.png "Square (4-length cycles)")

- Pentagon
  ![cycle-200-pentagon](images/gpml/3_cycle/200-pentagon.png "Pentagon (5-length cycles)")



## Findings
The recall values are stable with the triangle fraud patterns. With the square and pentagon fraud patterns, the recall values drop to 0.4-0.5 for some features.


# Example 4: Type of Fraud patterns

## Common parameters:
- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K
- False alert patterns: 1000 fan-in/out patterns with 3 vertices

## GPML Results
- 100 Pentagons (5-length cycles)
  ![type-100-pentagon](images/gpml/4_type/100-pentagon.png "100 Pentagons (5-length cycles)")

- 100 Fan-in/out (5 vertices)
  ![type-100-fan](images/gpml/4_type/100-fan.png "100 Fan-in/out (5 vertices)")

- 200 Pentagons (5-length cycles)
  ![type-200-pentagon](images/gpml/4_type/200-pentagon.png "200 Pentagons (5-length cycles)")

- 200 Fan-in/out (5 vertices)
  ![type-200-fan](images/gpml/4_type/200-fan.png "200 Fan-in/out (5 vertices)")


## Findings
In fan-in/out fraud patterns, there are trade-offs between precision and recall values, and recall values dropped to 0.2-0.4 in some feature combinations.