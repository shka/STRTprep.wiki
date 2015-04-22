# Installation of STRTprep

> This instruction is for the v3dev

To run STRTprep, you need (i) OSX or Linux, (ii) at least 8GB RAM, and (iii) enough storage space - for example, 100GB for processing of two 48-plex STRT libraries and three lanes of HiSeq sequencing per library.

## Installation of prerequisite softwares

First of all, you need to install several softwares to use Homebrew/Linuxbrew package management framework; STRTprep installs additional softwares via the Homebrew/Linuxbrew.

### OSX

- Check [Requirements](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements) of [Homebrew](https://github.com/Homebrew/homebrew), and install Command Line Tool for Xcode.

> DO NOT UPGRADE/INSTALL the Command Line Tools for Xcode version 6.3, released in April 8th! ([why?](http://stackoverflow.com/questions/29529455/missing-c-header-debug-after-updating-osx-command-line-tools-6-3)) Solution is downgrade to the version 6.2 - you can get the old version from [Xcode at Apple developer center](https://developer.apple.com/downloads/index.action?q=xcode). I did not test the version 6.3.1 in April 21st yet.

### Linux

- Check [Dependencies](https://github.com/Homebrew/linuxbrew#dependencies) of [Linuxbrew](https://github.com/Homebrew/linuxbrew).
- Installation of the following softwares **might** help you and Linuxbrew.
  - mysql-devel (for kent-tools on CentOS)
  - imake (for openssl on CentOS)
  - python-setuptools (for cmake on CentOS)

## Preparation of STRTprep folder for your project

STRTprep consists one folder containing configurations and scripts. It creates output files also in the folder after the execution. Therefore, one STRTprep folder is only for one project. You can give any name for the project folder, but here we use `STRTprep3.test` for example.

```
git clone -b v3dev https://github.com/shka/STRTprep.git STRTprep3.test
cd STRTprep3.test
```

> Do not contain space (or special character, which you need escape) in the pathname of (sequence-/index-/etc-)files and your project folder.

There is a script for installation of the additionally required softwares. You need to run it only once when you create the project folder, but before execution of the pipeline.

```
bin/install.sh
```

## Tips

- Microsoft Office 2011 (for mac) uses ";" (semicolon) instead of "," as column separater, when you use OSX with Europian regions. Please change the primary "Language" at System Preferences to, for example, US, if you would like to edit the CSV (comma-separated-values) files for the pipeline.