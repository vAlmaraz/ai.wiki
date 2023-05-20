There is no predefined input data and expected output. The algorithm will find patterns.

Techniques:
- Clustering: grouping objects in regions by similarity or shared features.
  - Hard clustering: each data point belongs to one single cluster
  - Soft clustering: each data point may belong to more than one cluster
- Visualization: the space of instances is observed in a space of smaller
dimension
- Dimensionality reduction: input data is grouped into subspaces
- Feature extraction: creating new attributes from original ones, reducing the number of attributes

Distance measures:

They must meet three characteristics: non negative, symmetry and triangle inequality (shortest path).
- Euclidean distance: ordinary distance, distance between A and B is the distance between xA and xB, and yA and yB. Downside: it doesn't take into account x and y measure units.
- Gaussian distance: normalize measure units in order to improve Euclidean distance. Downside: it doesn't take into account dependencies between variables.
- Mahalanobis distance: corrects the Gaussian dependencies issue
- Manhattan
- Pearson correlation
- Kendall correlation

# K-Means

- When: data mining; the number of clusters is known
- Pros: easy
- Cons: not valid for non spherical shapes
- Technique: choosing random centers, euclidean cuadratic distance

# K-Medoids

- When: the number of clusters is known
- Pros: fast grouping, easy to scale to big amount of data
- Technique: choosing data points as center

# Hierarchical clustering

- Pros: no need to specify number of clusters, visualization can guide the selection
- Technique: agglomerative (bottom-up approach: each data point is a cluster and it merges it) or divisive (top-down approach: all data points in one cluster and it splits it)

# Self-organizing map (SOM)

- When: 2D and 3D visualization, or reducing dimensionality

# Fuzzy c-Means

- When: number of clusters is known and they overlap

# Gaussian mixture models

- When: data point may belong to multiple clusters, clusters have different sizes and correlation structures