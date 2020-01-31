

## Analytical Methods

We are in the process of scoping out the suite of specific analytical methods that should be included in SPAT. 

Analytical methods differ in terms of:

- the level of data resolution they can be applied to
- the number and type of variables they can handle

The table below is an early attempt of matching analytical methods to data characteristics. **Bold** labels indicate methods currently covered in *SPATFunctions*. *Italic* labels indicate methods planned for the current development phase. Regular labels indicate ideas for future work.

**Method** |  **Variables**  | **Samples** | **Time Series** | **Summaries**
-- |  -- | -- | --  | -- 
**Pairwise Correlations** |  2 numeric variables  | X (after summarizing) | X | X (if have multiple years)
**Classification Intervals** |   1 numeric var |  X | X | X
**K-means Clustering** |  2 to *n*  numeric vars |  X | X | X
**Recursive Partitioning**|   1 to *n* numeric or categorical var |  X | X | X
*Dynamic Factor Analysis* |  1 numeric variable  | X (after summarizing) | X | X (if have multiple years)
*Dynamic Time Warping* |  1 numeric variable  | X (after summarizing) | X | X (if have multiple years)

### Implementation Overview

#### Pairwise Correlation

Combines functions from base R, *{corrr}* , *{corrplot}* ,*{TTR}*|


#### Classification Intervals

built around functions from the  *{classInt}* package. 


#### K-means Clustering

*kmeans()* is in base R *{stats}* 


#### Recursive Partitioning

 *{rpart}* , and exploring others


#### Dynamic Factor Analysis

To be determined. several candidate packages to build on.


#### Dynamic Time Warping

To be determined. several candidate packages to build on.


