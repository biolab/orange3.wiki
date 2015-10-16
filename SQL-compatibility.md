### Data
- [x] SQL Table [O(1)]
- [x] Data Info [O(1)]
- [ ] X Data Sampler
- [x] Select Columns [O(1)]
- [x] Select Rows [O(1)], **FIX**: Purging
- [x] Data Table [O(1)], **LIMITED** to 2**32 - 1 rows
- [ ] X Rank
- [ ] X Merge Data
- [ ] X Concatenate
- [ ] X Impute
- [ ] X Edit Domain, works on small through automatic DL/conversion
- [x] Python Script
- [ ] ? Image Viewer (untested)
- [ ] Continuize, works on small through automatic DL/conversion
- [x] Discretize [O(n)], **IMPROVEMENT**: could check if large data and sample automatically
- [ ] X Feature Constructor
- [ ] X Purge Domain
- [x] Save [O(n)]

### Visualize

- [x] Box plot [O(1)]
- [x] Distributions [O(1)], binning **O(n)**
- [x] Scatter Map [O(1)]
- [ ] X Heat Map -> SQL compatibility planned
- [ ] Linear Projection [**O(n)**] -> works by downloading data; sampling planned
- [x] Sieve Diagram [O(1)]
- [x] Mosaic Display [O(1)]
- [ ] Scatter plot [**O(n)**] -> works by downloading data; sampling planned
- [ ] X Venn Diagram -> does not work with SQL (yet)
- [x] Parallel Coordinates, Anze can you test this?

***

X ... does not work with SQL (e.g. uses data.X or similar)

E ... error (is supposed to work with SQL, but currently has bugs)