This package is available for Ubuntu.
It is hosted in 2 places; LaunchPad and the OpenSUSE Build Service (OBS). Both hosts should contain up-to-date packages for all currently maintained versions of Ubuntu. The only differences between the two is that LaunchPad is the development focus for the packaging source of this package for all Debian-based distributions supported, and OBS has packages in repositories for many other distributions.
There is really no difference between the two hosts when just consuming the package, but to aid a choice, a rule of thumb could be:-
* If you only use Ubuntu then use the LaunchPad repository.
* If you use multiple distributions choose the OBS repository.

# To setup the LaunchPad Personal Package Archive (PPA) (repository)
This package is available in a Personal Package Archive (PPA). If you add this PPA to your software sources then you can easily install, update and remove the package.

To view the details of this PPA please follow the link below:-
* https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils

To add this PPA to your system please type the following:-
* sudo apt-get install software-properties-common
* sudo add-apt-repository ppa:m-grant-prg/utils

# To setup the OpenSUSE Build Service repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=dnsmasq-logrotate
* Select 'Ubuntu'
* Select 'Add repository and install manually'
* Follow the instructions given.

# To install this package
* sudo apt-get update
* sudo apt-get install dnsmasq-logrotate
* sudo dnsmasq-postrotate.sh --setup

# To uninstall this package
* sudo apt-get remove dnsmasq-logrotate
