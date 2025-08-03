# Propose of the lab
The propose of the lab is to learn Hierarchical and DBSCAN clusterings by applying them to real-world data.
Also, the pros and cons of Hierarchical clustering and DBSCAN clustering can be learned by analyzing and comparing their result.

# Insights
Hierarchical clustering is more adaptive than DBSCAN in the sense that there are less parameters to play with.
On the other hand, DBSCAN is more flexible, its behavior can be fine tuned by more parameters, which also makes it more difficult to choose best parameters.

From the visualization, it can be seen that results produced by Hierarchical clustering is quite spherical, and the dendrogram is also pretty balanced.
However, no conclusion can be drawn for DBSCAN, as it fails to produce meaningful clusters.

# Challenge
When I tried to draw the dendrogram, I first tried to define the linkage by `linked = linkage(df_scaled)`, and the generated plot looks quite skewed, which does not help understanding the hierarchy structure.
So I added `method='ward'` as a parameter to minimize the variance within clusters, and the generated plot looks much clearer.