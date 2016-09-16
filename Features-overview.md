# Features

## Metabolite Analysis (for a lack of a better name)
Metabolite analysis (MA) is a tool that allows users to upload time-series data with metabolite/protein levels across comparison groups (comparison groups here can vary, but an example is each patient compared with himself over multiple time points). This feature computes statistical significance via two-sided t-tests. It affords visualizing the trends across comparison groups via interactive graphs and tables.

D3.js is used as the primary plotting library, with everything else being hand-written.

See: [implementation details](https://github.com/UCLA-BD2K/metaprot/wiki/Feature-implementation#metabolite-analysis-ma)

***

## Temporal Pattern Recognition Analysis 