# Installation of STRTprep

## Installation of prerequisite softwares

> This instruction is for the v3dev

For installation of the basal softwares to prepare your (copy of) STRTprep, check the following requirements; but you do not need to install Homebrew or Linuxbrew themselves into your system.

* **OSX** - Check [Requirements](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements) of [Homebrew](https://github.com/Homebrew/homebrew), and install Command Line Tool for Xcode.

> `xcode-select --install` on your Terminal.app, for easy install of Command Line Tools.

> DO NOT UPGRADE/INSTALL the Command Line Tools for Xcode version 6.3, released in April 8th! ([why?](http://stackoverflow.com/questions/29529455/missing-c-header-debug-after-updating-osx-command-line-tools-6-3)) Solution is downgrade to the version 6.2 - you can get the old version from [Xcode at Apple developer center](https://developer.apple.com/downloads/index.action?q=xcode).

* **Linux** - Check [Dependencies](https://github.com/Homebrew/linuxbrew#dependencies) of [Linuxbrew](https://github.com/Homebrew/linuxbrew).

Moreover, you might need more packages as follows.

- mysql-devel (for kent-tools on CentOS)
- imake (for openssl on CentOS)
- python-setuptools (for cmake on CentOS)


## Preparation of STRTprep folder for your project

STRTprep consists one folder containing configurations and scripts. One STRTprep folder is for one project. You can give any name for the project folder, but here we use `STRTprep3.test` for example.

```
git clone -b v3dev https://github.com/shka/STRTprep.git STRTprep3.test
cd STRTprep3.test
```

There is a script for installation of the additionally required softwares. You need to run it only once when you create the project folder.

```
bin/install.sh
```

After the installation, you need to load configuration written in `bin/setup.sh` into your shell environment, everytime when you would like to proceed tasks within the project folder.


## Tips

- Do not contain space (or special character, which you need escape) in the pathname of (sequence-/index-/etc-)files and your project folder.
- Microsoft Office 2011 (for mac) uses ";" (semicolon) instead of "," as column separater, when you use OSX with Europian regions. Please change the primary "Language" at System Preferences to, for example, US, if you would like to edit the CSV (comma-separated-values) files for the pipeline.