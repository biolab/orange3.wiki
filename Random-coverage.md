Random timeouts
---------------

```
======================================================================
ERROR: test_pause_continue (Orange.widgets.visualize.tests.test_owmosaic.MosaicVizRankTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:\projects\orange3-75xll\build\.test\lib\site-packages\Orange\widgets\visualize\tests\test_owmosaic.py", line 256, in test_pause_continue
    self.process_events(until=lambda: self.vizrank.saved_progress > 20)
  File "C:\projects\orange3-75xll\build\.test\lib\site-packages\Orange\widgets\tests\base.py", line 194, in process_events
    raise TimeoutError()
TimeoutError
----------------------------------------------------------------------
```
+2 for the above

```
======================================================================
ERROR: test_base (Orange.widgets.utils.tests.test_webview.WebviewWidgetTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/travis/build/biolab/orange3/build/travis-test/Orange/widgets/utils/tests/test_webview.py", line 22, in test_base
    svg = self.process_events(lambda: w.svg())
  File "/home/travis/build/biolab/orange3/build/travis-test/Orange/widgets/tests/base.py", line 196, in process_events
    raise TimeoutError()
TimeoutError
```