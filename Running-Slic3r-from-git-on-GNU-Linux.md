The commands to install some of the packages are aimed at Debian/Ubuntu (apt-based) derivatives. Other distributions should have these packages, but precise names may vary and the command used to install them may be different. To see package names and commands for some other popular distributions, see the end of this page.

The following procedure has been tested on Ubuntu 14.04 LTS, for openSUSE 13.2 see below.

## About Branches
There's two major branches of Slic3r -- stable and master.
* `stable` is mostly concerned with bugfixes, and should be suitable for everyone. It will not have the newest features in it (because they're less well-tested).
* `master` is the newest code in the repository; it is the "bleeding edge". Use this if you don't mind running into some bugs, but want to play with new features and fixes.

## About perl
Slic3r works fine with Perl 5.12, 5.14, 5.18, 5.20, 5.22: in other words all versions except for 5.16. If your distribution ships 5.16 it is recommend that you use [Perlbrew](http://perlbrew.pl/) for installing an alternative user-land perl.

## Install dependencies through the package manager
Install the following packages:


###Modern Ubuntu/Debian
```` bash
sudo apt-get install -y build-essential
sudo apt-get build-dep slic3r
````

###Older Ubuntu/Debian (version of Slic3r in package repository is older than 1.2.x)
```` bash
sudo apt-get install -y git build-essential libgtk2.0-dev libwxgtk2.8-dev libwx-perl libmodule-build-perl libnet-dbus-perl libexpat1-dev
````

If you also want the 3D preview you need to install these too:
```` bash
sudo apt-get install -y libxmu-dev freeglut3-dev libwxgtk-media2.8-dev
````

If you're using perlbrew, install cpanm this way:

```` bash
perlbrew install-cpanm
````

Otherwise, install cpanm this way:

```` bash
sudo apt-get install curl
curl -L http://cpanmin.us | sudo perl - --sudo App::cpanminus
````

## Install Boost

Install the following packages:
###Most Debian-based distros (Ubuntu, etc)
```` bash
sudo apt-get install libboost-thread-dev libboost-system-dev libboost-filesystem-dev
````

###Ubuntu 12.04 LTS Instructions
```` bash
sudo add-apt-repository ppa:boost-latest/ppa
sudo apt-get update
sudo apt-get install libboost-thread1.55-dev libboost-system1.55-dev
````

## Get Slic3r (stable)

```` bash
git clone https://github.com/alexrj/Slic3r.git
cd Slic3r
git checkout -b origin/stable 
````

Note: If you want to get master, run the following command:
```` bash
git checkout -b origin/master 
````

Hint: use git pull to update your copy if you've already cloned the repository.  <current_branch> is usually either `master` or `stable`.
```` bash
git pull origin <current_branch>
````
## Install dependencies
### Using perlbrew
```` bash
sudo CPANM=~/perl5/perlbrew/bin/cpanm perl Build.PL
sudo CPANM=~/perl5/perlbrew/bin/cpanm perl Build.PL --gui
````

### Everyone else:
```` bash
cpanm --local-lib=~/perl5 local::lib && eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)
````

```` bash
perl Build.PL
perl Build.PL --gui
````


Create a file in your favorite text editor, call it `slic3r` and paste the following into it:
```` bash
#!/bin/sh
eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)
perl ./slic3r.pl
````
Mark it as executable with `chmod +x slic3r`


If you get an error where CppGuess fails to build, use 
````
export LDLOADLIBS=-lstdc++
````
to set that flag and then try running `perl Build.PL` again. CppGuess usually only needs to be built once, so subsequent builds of Slic3r should not require that flag.

## Running Slic3r

Slic3r can now be run:

```` bash
./slic3r.pl
````
or (if you made the file above)
```` bash
./slic3r
````
## Other Distributions

### Debian 8 (Jessie)

Use the fork https://github.com/lordofhyphens/Slic3r which is a patchset to produce a Debian package of current Slic3r.

Alternatively, install local::lib via
`sudo apt-get install liblocal-lib-perl`
eval $(perl -Mlocal::lib)

### openSUSE 13.2

```` bash
Add opensuse build service repository with Parse::PMfile
zypper ar -r http://download.opensuse.org/repositories/devel:/languages:/perl:/CPAN-P/openSUSE_13.2/devel:languages:perl:CPAN-P.repo  -n build:perl:cpan-p -f

Install required packages
zypper install git-core curl perl-Wx perl-App-cpanminus perl-ExtUtils-CppGuess perl-Moo perl-threads perl-Math-PlanePath perl-Class-Accessor perl-Parse-PMFile wxWidgets-ansi-devel libXmu-devel libXi-devel

Clone code
git clone https://github.com/alexrj/Slic3r.git

Change to cloned directory
cd Slic3r

Build base program
perl Build.PL

Build GUI
perl Build.PL --gui

Run Slic3r
./slic3r.pl
````

### Fedora 17 package equivalents

```` bash
sudo yum install git curl gcc-c++ perl-Wx \
    perl-Module-Build perl-App-cpanminus perl-Moo
cpanm --local-lib=~/perl5 local::lib && eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)
perl Build.PL
perl Build.PL --gui
````

### Fedora 18 package equivalents

```` bash
sudo yum install git curl gcc-c++ perl-Wx \
    perl-Module-Build perl-App-cpanminus perl-Moo \
    perl-Math-PlanePath perl-Boost-Geometry-Utils perl-Math-Clipper \
    perl-Math-ConvexHull perl-Math-Geometry-Voronoi perl-parent \
    perl-Growl-GNTP perl-Class-XSAccessor perl-XML-SAX-ExpatXS \
    perl-Math-ConvexHull-MonotoneChain perl-ExtUtils-XSpp \
    perl-ExtUtils-CppGuess perl-ExtUtils-Typemaps-Default \
    perl-Capture-Tiny perl-Test-Base perl-Test-Differences \
    perl-Text-Diff perl-Module-Build-WithXSpp
````

### Gentoo package equivalents

#### Via overlay:
```` bash
layman -a axs
emerge =media-gfx/Slic3r-9999
````

#### Building by Hand:
NOTE -- letting App-cpanminus do its thing on a Gentoo Linux system has a high chance of messing up your system image!  Proceed with caution.

```` bash
layman -a perl-experimental-snapshots
emerge App-cpanminus
emerge dev-perl/Moo
````

(You might still need to run `sudo perl Build.PL` and `sudo perl Build.PL --gui` after that one.)