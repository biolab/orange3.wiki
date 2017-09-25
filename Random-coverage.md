Coverage reports for some PRs report decrease in overall coverage, sometimes even when PR does not touch code at all. The following list links to the parts of code that are only sometimes tested. The problem can be fixed by writing a test that **always** test the linked code.

Widgets
-------
* https://codecov.io/gh/biolab/orange3/compare/ca9292e02ff80eb4c14c124f7e4bf270fb2795da...1caa8135965b9b4e69728d38cee03e8624746e1f/src/Orange/widgets/visualize/owmap.py
* https://codecov.io/gh/biolab/orange3/compare/1a4652ab07fb1d4e4246f87c7f716d4783abea92...959a79e14344856da534d7dc1bc0b4f1f92aaaa4/src/Orange/widgets/visualize/owmap.py 
* https://codecov.io/gh/biolab/orange3/compare/ca9292e02ff80eb4c14c124f7e4bf270fb2795da...1caa8135965b9b4e69728d38cee03e8624746e1f/src/Orange/widgets/utils/webview.py
* https://codecov.io/gh/biolab/orange3/compare/1a4652ab07fb1d4e4246f87c7f716d4783abea92...1278e52be21ab21173f6d5e3d8199f2e05c6c660/src/Orange/widgets/evaluate/owconfusionmatrix.py
* https://codecov.io/gh/biolab/orange3/compare/1a4652ab07fb1d4e4246f87c7f716d4783abea92...959a79e14344856da534d7dc1bc0b4f1f92aaaa4/src/Orange/widgets/gui.py
* https://codecov.io/gh/biolab/orange3/compare/abe0866504b754a19e32b67e84d062e8bc4f72dc...700dd686ff647296bc3f47d3ddcf913cd0fe25f9/src/Orange/widgets/visualize/owmosaic.py

Random test fails
-----------------
* https://travis-ci.org/biolab/orange3/jobs/273339136