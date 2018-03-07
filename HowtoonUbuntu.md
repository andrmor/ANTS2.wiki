Due to variety of Linux configurations, it is difficult to provide a single recipe that "just works". The better strategy might be to focus on several configurations based on most popular distributions. Here I will start from building working configuration on fresh install of Ubuntu 16.04 LTS (Xenial Xerus), however this also must work for other Ubuntu 16.04-based distros, for example, Linux Mint 18.3

Configuration:
* Ubuntu 16.04 LTS x86-64 (64-bit)
* Qt 5.10.1
* ROOT 6.12.06
* ANTS2 from development branch
* Optional: CUDA 9.1.85

Walkthrough:
* Update your system.
* Download Qt 5.10.1 for Linux 64-bit offline installer from the [Qt Offline Installers page](https://www1.qt.io/offline-installers) or from this [direct link](http://download.qt.io/official_releases/qt/5.10/5.10.1/qt-opensource-linux-x64-5.10.1.run) 
* Give it executable permissions and run as root. It asks for login, but it is optional and can be bypassed with "Skip" button. Accept default installation folder. Select the components according to the figure below:
[[img/Qt_5.10.1_Components.png|alt=Check "Desktop gcc 64-bit", "Qt Charts", "QtData Visualization", "Qt Virtual Keyboard", "Qt Web Engine", "Qt Script (Deprecated)" and "Tools"]]
* Accept licence agreement and proceed with installation
* Download ROOT 6.12.06 binary for Ubuntu 16 gcc5.4 from [this page](https://root.cern.ch/content/release-61206) or from [direct link](https://root.cern.ch/download/root_v6.12.06.Linux-ubuntu16-x86_64-gcc5.4.tar.gz)
* Unpack it to /opt/root
* add line . /opt/root/bin/thisroot.sh to ~/.profile
* restart desktop environment (log out and log back in)

