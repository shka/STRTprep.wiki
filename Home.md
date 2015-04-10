# Installation of prerequisite softwares

> This instruction is for the version 2.0.0 or later.

For installation of the basal softwares to prepare your (copy of) STRTprep, check the following requirements; but you do not need to install Homebrew or Linuxbrew themselves into your system.

* **OSX** - Check [Requirements](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements) of [Homebrew](https://github.com/Homebrew/homebrew), and install Command Line Tool for Xcode.

> `xcode-select --install` on your Terminal.app, for easy install of Command Line Tools.

> DO NOT UPGRADE/INSTALL the Command Line Tools for Xcode version 6.3, released in April 8th! ([why?](http://stackoverflow.com/questions/29529455/missing-c-header-debug-after-updating-osx-command-line-tools-6-3)) Solution is downgrade to the version 6.2 - you can get the old version from [Xcode at Apple developer center](https://developer.apple.com/downloads/index.action?q=xcode).

* **Linux** - Check [Dependencies](https://github.com/Homebrew/linuxbrew#dependencies) of [Linuxbrew](https://github.com/Homebrew/linuxbrew).

Moreover, you might need more packages as follows.

- mysql-devel (for kent-tools on CentOS)
- imake (for openssl on CentOS)
- python-setuptools (for cmake on CentOS)

# Preparation of STRTprep for your project

Then clone STRTprep to your disk with a name as you like - `STRTprep.test` for example.

```
git clone https://github.com/shka/STRTprep.git STRTprep.test
cd STRTprep.test
```

There is an installation script for additional softwares. The script installs Homebrew or Linuxbrew, and more softwares to run analysis within your STRTprep.

```
bin/install.sh
```

When you failed the installation, once remove the installation folder by `rm -rf .homebrew`, then retry again.

> You can install mariadb (MySQL) by yourself, when it is difficult to install via the installation script.
