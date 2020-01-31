

## Analytical Methods

We are in the process of scoping out the suite of specific analytical methods that should be included in SPAT. 

Analytical methods differ in terms of:

- the level of data resolution they can be applied to
- the number and type of variables they can handle

The table below is an early attempt of matching analytical methods to data characteristics. **Bold** labels indicate methods currently covered in *SPATFunctions*. *Italic* labels indicate methods planned for the current development phase. Regular labels indicate ideas for future work.

**Method** | **Description** | **Package** | **Variables**  | **Samples** | **Time Series** | **Summaries**
-- | -- | -- | -- | -- | --  | -- 
**Classification Intervals** | TBI | *{classInt}* |  1 numeric var |  X | X | X
**K-means Clustering** | TBI | *kmeans()* is in base R *{stats}* |  2 to *n*  numeric vars |  X | X | X
**Recursive Partitioning**| TBI | *{rpart}* , andexploring others |  1 to *n* numeric or categorical var |  X | X | X
*Basic Covariation Matrices* | TBI | various options, need to think how to handle transformations (e.g. wavelet) | 1 numeric variable  | X (after summarizing) | X | X (if have multiple years)
*Dynamic Factor Analysis* | TBI | various options | 1 numeric variable  | X (after summarizing) | X | X (if have multiple years)
*Dynamic Time Warping* | TBI | {dtw} package | 1 numeric variable  | X (after summarizing) | X | X (if have multiple years)



