Textual version of the YAML for AppVeyor (used for Win32 builds), minus the deployment key for Bintray.
Important here because of the PowerShell scripts used to build Slic3r and then package it. 
````
version: 1.3.0-{branch}-{build}
image: WMF 5
init:
- ps: iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/appveyor/ci/master/scripts/enable-rdp.ps1'))
environment:
  LDLOADLIBS: -lstdc++
  SLIC3R_STATIC: 1
install:
- ps: >-
    if (!(Test-Path "C:\users\appveyor\strawberry.msi")) {

    wget "http://strawberryperl.com/download/5.22.2.1/strawberry-perl-5.22.2.1-32bit.msi" -o "C:\users\appveyor\strawberry.msi" | Write-Output

    cmd /c "msiexec.exe /quiet /qn /norestart /i C:\Users\appveyor\strawberry.msi"

    }

    rm -r C:\min* -Force

    rm -r C:\msys* -Force

    rm -r C:\cygwin* -Force

    rm -r C:\Perl -Force

    $PERLDIR = 'C:\Strawberry'

    $env:Path = "C:\Strawberry\c\bin;C:\Strawberry\perl\bin;C:\Strawberry\perl\vendor\bin;" + $env:Path

    if(Test-Path -Path 'C:\Strawberry' ) {

    copy C:\Strawberry\c\bin\gcc.exe C:\Strawberry\c\bin\cc.exe

    cmd /c mklink /D C:\Perl C:\Strawberry\perl

    mkdir C:\dev

    if (!(Test-Path "C:\users\appveyor\boost.1.59.0.7z")) {

    Add-AppveyorCompilationMessage -Message "Re-installing Boost"

    cmd /c mklink /D C:\dev\boost_1_59_0 C:\Libraries\boost_1_59_0

    cd C:\dev\boost_1_59_0

    ./bootstrap.bat mingw

    ./b2 --clean-all

    ./b2 toolset=gcc link=static runtime-link=static variant=release

    } else {

    Add-AppveyorCompilationMessage -Message "Extracting cached archive."

    cmd /c "7z x C:\Users\appveyor\boost.1.59.0.7z -oC:\dev"

    }

    mkdir C:\dev\CitrusPerl

    cmd /C mklink /D C:\dev\CitrusPerl\mingw32 C:\Strawberry\c

    cd C:\projects\slic3r

    cpanm ExtUtils::Typemaps::Basic

    cpanm ExtUtils::Typemaps::Default

    cpanm local::lib

    Add-AppveyorCompilationMessage -Message "Finished install script."

    rm -r 'C:\Program Files\Git\usr\bin' -Force

    } else {

    Add-AppveyorCompilationMessage -Message "No strawberry perl!"

    }
cache:
- C:\Users\appveyor\boost.1.59.0.7z
- C:\projects\slic3r\local-lib
build_script:
- ps: >-
    if (Test-Path "C:\Users\appveyor\boost.1.59.0.7z") {

    $env:Path = "C:\Strawberry\c\bin;C:\Strawberry\perl\bin;" +     $env:Path
      rm -r 'C:\Program Files (x86)\Microsoft Vis*\bin' -Force
      Add-AppveyorCompilationMessage -Message "Building Slic3r XS"
      mkdir local-lib
      Invoke-Expression "$(perl -Mlocal::lib=C:\projects\slic3r\local-lib)"
      cpan Alien::wxWidgets
      perl Build.pl
      Add-AppveyorCompilationMessage -Message "Building GUI"

      perl Build.pl --gui
      Add-AppveyorCompilationMessage -Message "Making ZIP package"
      cd utils
      ./package_win32.ps1
    }

    if (!(Test-Path "C:\Users\appveyor\boost.1.59.0.7z")) {

    cmd /c "7z a C:\users\appveyor\boost.1.59.0.7z C:\dev\boost_1_59_0 -xr!*.o -xr!*lib*-msvc-*"

    }

    if (!(Test-Path C:\project\slic3r\slic3r.par)) {

    Add-AppveyorCompilationMessage -Message "Failed to package!" -Category Error

    return 1

    }
test: off
artifacts:
- path: .\slic3r*zip
  name: slic3r-dev
before_deploy:
- ps: >-
    [Environment]::SetEnvironmentVariable("packagevar", "Slic3r_Branches", "User")

    If ($env:APPVEYOR_REPO_BRANCH -eq "master") { $env:packagevar = 'slic3r_dev' } else { $env:packagevar = 'Slic3r_Branches' }
````