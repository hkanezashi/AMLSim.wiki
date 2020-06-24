Statistical Features of the Generated Graphs

# Example 1: Sparse Graph
27,770 accounts (vertices), 55,963 transactions (edges), 100 fraud patterns (triangles), 1000 false alert patterns (fan-in/out with 5 vertices)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033584904_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033593661_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033598625_diameter.png)

In this sparse network, the degree distribution follows the power-law (like scale-free network).
The diameter transition is unstable while adding new transaction edges.

![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033607205_gpml.png)

The F1-scores are almost stable in many combinations of graph features. The recall value is mostly 1.0 while the precision is 0.18.


# Example 2: Medium Graph

27,770 accounts (vertices), 90,457 transactions (edges), 100 fraud patterns (triangles), 1000 false alert patterns (fan-in/out with 5 vertices)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033685982_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033694760_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033702156_diameter.png)

The degree distribution does not follow for some account vertices with small degrees (less than 5).

![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033707944_gpml.png)

The results of GPML are more stable than those of the sparse network.
The F1-scores are almost stable in many combinations of graph features. The recall value is mostly 1.0 while the precision is 0.18.
The best combinations with the largest F1-score have 1-hop Egonet and 2-hop Egonet features.



# Example 3: Dense Graph

27,770 accounts (vertices), 161,299 transactions (edges), 100 fraud patterns (triangles), 1000 false alert patterns (fan-in/out with 5 vertices)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033730825_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033739708_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033745386_diameter.png)

There are few accounts (vertices) with small degrees (less than 10).
The diameter constantly decreases, and the average distance is almost stable with consistency.

![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033752800_gpml.png)

The recall does not drastically change (from 0.8 to 1.0) with almost all combinations of graph features.
With 1-hop Egonet features, the precision and F1-score increases a little.


# Example 4: Very Dense Graph

27,770 accounts (vertices), 275,356 transactions (edges), 100 fraud patterns (triangles), 1000 false alert patterns (fan-in/out with 5 vertices)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034662927_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034432802_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034655789_diameter.png)

![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034444744_gpml.png)


