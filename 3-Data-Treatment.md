### Concepts

To be included

### Key Functions

**Function** | **Purpose**
-- | --
*shiftSeries()* | applies offsets to the series in a data frame. For now it is a wrapper function for applying lead() or lag() from {dplyr} to each column. Looking for a more efficient implementation.
*transformData()* | applies various data transformations to a data frame (log, percent rank, z-score), including type-specific handling of special cases (e.g. 0 values in log transform)


