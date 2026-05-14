This documentation is written in [Markdown][url01].

_Markdown_ files end in **.md**. You need a program to translate _Markdown_ code into **.html**. The Makefile and build scripts are written to execute the [Sphinx][url02] compiler, which is capable of translating **.md** files into a variety of target formats. It is also capable of extracting documentation from the source code of certain programming languages, and formatting that into
target representation.

## Publish changes online

* This repository is enabled with github actions that will build, and publish the html pages on a seperate branch `gh_pages`. 
* When you commit and push changes to the main branch on github, the github action is triggered.
* Once triggerred, it takes a few seconds before you can see the changes online.

## Build webpages locally

_Sphinx_ installation documentation is available [here][url03].

Below are TLDR steps to build html pages locally.

**Install Dependencies**
```
git clone https://github.com/cmu-mfi/cmu-mfi.github.io.git
cd ./cmu-mfi.github.io
python -m venv ./.venv

# Linux/macOS Terminal
source .venv/bin/activate

# Windows CMD
call .venv\Scripts\activate.bat

pip install -U sphinx sphinx_rtd_theme myst_parser sphinx_copybutton sphinx_design
```

**Build doc**
```
cd cmu-mfi.github.io

# Linux/macOS Terminal
source .venv/bin/activate

# Windows CMD
call .venv\Scripts\activate.bat

cd doc
make html
```

The HTML pages are in `doc/_build/html`.  


[url01]: https://www.markdownguide.org/ "Markdown Homepage"
[url02]: https://www.sphinx-doc.org/ "Sphinx Homepage"
[url03]: https://www.sphinx-doc.org/en/master/usage/installation.html "Sphinx Installation Instructions"

