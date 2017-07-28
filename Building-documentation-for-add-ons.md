1. In your project:<br>
   `mkdir doc`<br>
   `cd doc`<br>
   `mkdir widgets`<br>
   `cd widgets`<br>
   `mkdir images`<br>
   `mkdir icons`<br>
2. Add .rst documentation files to doc/widgets.<br>
   Add .png icons to doc/widgets/icons.<br>
   Add .png images to doc/widgets/images.<br>
3. In doc/ run:<br>
   `sphinx-quickstart`<br>
   Follow instructions.
   This will create a makefile, make.bat, conf.py and index.rst.<br>
4. In conf.py uncomment line 46 and set `source_encoding = 'utf-8'`<br>
5. In orangecontrib/name_of_addon/widgets/\_\_init\_\_.py add (with the final URL fixed):<br>
   `# Location of widget help files.`<br>
   `WIDGET_HELP_PATH = (`<br>
      `# Used for development.`<br>
      `# You still need to build help pages using`<br>
      `# make htmlhelp`<br>
      `# inside doc folder`<br>
      `("{DEVELOP_ROOT}/doc/_build/htmlhelp/index.html", None),`<br>

      `# Online documentation url, used when the local documentation is available.`<br>
      `# Url should point to a page with a section Widgets. This section should`<br>
      `# includes links to documentation pages of each widget. Matching is`<br>
      `# performed by comparing link caption to widget name.`<br>
      `("http://orange3-name_of_project.readthedocs.io/en/latest/", "")`<br>
6. In setup.py add as the final entry point to ENTRY_POINTS (with the final URL fixed):<br>
    `# Register widget help`<br>
    `"orange.canvas.help": (`<br>
        `'html-index = orangecontrib.name_of_project.widgets:WIDGET_HELP_PATH',),`<br>
7. `python setup.py develop`<br>
8. `cd doc`<br>
   `make htmlhelp`<br>
9. Test whether F1 works on your local build and if it does, push to Github.

Widget matches documentation file comparing widget name (not file name) and documentation title (not file name). Widget name and title must be the same.

!Note!
`html help` will only work with recommonmark==0.4.0 and CommonMark==0.5.4. Does not work well with CommonMark==0.7.3.