elcome to the doc-susemanager wiki!


## How to build

### Install `daps`

Use the package(s) from `Documentation:Tools`, not the one(s) from openSUSE 13.x or Leap 42.x !

For Tumbleweed users (adapt accordingly if you're not running Tumbleweed)

    sudo zypper ar http://download.opensuse.org/repositories/Documentation:/Tools/openSUSE_Tumbleweed doc
    sudo zypper in daps
    sudo zypper in xerces-j2
    sudo zypper in jing

### Build

    daps -d DC-create-suma3-quickstart html

If you get

    ERROR: Could not determine the DocBook stylesheet location by resolving "http://docbook.sourceforge.net/release/xsl-ns/current/" via xmlcatalog

then

    sudo zypper in docbook_5 docbook5-xsl-stylesheets
