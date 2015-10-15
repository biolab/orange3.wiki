### Data
- [x] SQL Table [O(1)], missing type-hints
- [x] Data Info [O(1)]
- [ ] X Data Sampler
- [x] Select Columns [O(1)]
- [x] Select Rows [O(1)]
- [x] Data Table [**O(n)**]
- [ ] X Rank
- [ ] X Merge Data
- [ ] X Concatenate
- [ ] X Impute
- [ ] X Edit Domain
- [x] Python Script
- [ ] ? Image Viewer (untested)
- [ ] E Continuize
- [x] Discretize [O(n)]
- [ ] X Feature Constructor
- [ ] X Purge Domain
- [x] Save [O(n)]

### Visualize

- [x] Box plot [O(1)]
- [x] Distributions [O(1)], binning **O(n)**
- [ ] Scatter Map [O(1)] -> STOPPED WORKING!
- [ ] X Heat Map -> SQL compatibility planned
- [x] Linear Projection [**O(n)**] -> works by downloading data; sampling planned
- [x] Sieve Diagram [O(1)]
- [x] Mosaic Display [O(1)]
- [x] Scatter plot [**O(n)**] -> works by downloading data; sampling planned
- [ ] X Venn Diagram -> does not work with SQL (yet)
- [x] Parallel Coordinates

***

X ... does not work with SQL (e.g. uses data.X or similar)

E ... error (is supposed to work with SQL, but currently has bugs)