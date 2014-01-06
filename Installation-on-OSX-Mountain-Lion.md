Orange 3 is currently in development, so we do not provide binary packages.

Here is what you need to do on a fresh install of OSX Mountain Lion to get a working Orange Canvas:

**Install XCode** from the AppStore (needed because it includes compilers).

**Install XCode Command Line Tools** (open XCode Preferences > Downloads).

Install homebrew package manager by executing:
```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

Enable science packages and install dependencies:
```
brew tap homebrew/science
brew install python3 gfortran qt suite-sparse swig
```

Install and activate virtual environment:
```
pip3 install virtualenv
virtualenv -p python3 orange3env
source orange3env/bin/activate
```

Install PyQt4:

Download [sip](http://www.riverbankcomputing.com/software/sip/download) and [PyQt4](http://www.riverbankcomputing.com/software/pyqt/download) source. Unpack and install each with (and make sure you run these commands while your virtual environment is activated!):
```
python configure.py
make -j4
make install
```

Clone orange repository and open it:
```
git clone https://github.com/biolab/orange3
cd orange3
```

Install python modules:
```
pip install numpy
pip install -r requirements.txt
```

Build Orange:
```
python setup.py develop
```

Run Orange Canvas
```
python -m Orange.canvas
```