### Data
- [x] SQL Table [**O(n)** for varchar columns], missing type-hints
- [x] Data Info [**O(n)**]
- [ ] X Data Sampler
- [x] Select Columns [O(1)]
- [x] Select Rows [**O(n)** to check output size?]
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

- [x] Box plot [O(n)]
- [x] Distributions [O(n)]
- [x] Heat map [O(n)]
- [ ] X Parallel Coordinates
- [x] Mosaic [O(n)], error on cont. data (fix discretization)
- [x] Scatter plot [O(n)], error when connected, then works; send selection does not work
- [x] Sieve Diagram [O(n)], error on cont. (fix discretization)


***

X ... does not work with SQL (e.g. uses data.X or similar)

E ... error (is supposed to work with SQL, but currently has bugs)