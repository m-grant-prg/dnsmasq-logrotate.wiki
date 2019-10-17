This package is available for Ubuntu. It is hosted on LaunchPad.
# To setup the LaunchPad Personal Package Archive (PPA) (repository)
This package is available in a Personal Package Archive (PPA). If you add this PPA to your software sources then you can easily install, update and remove the package.

To view the details of this PPA please follow the link below:-
* https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils

To add this PPA to your system please type the following:-
* sudo apt-get install software-properties-common
* sudo add-apt-repository ppa:m-grant-prg/utils

# To install this package
* sudo apt-get update
* sudo apt-get install dnsmasq-logrotate
* sudo dnsmasq-postrotate.sh --setup

# To uninstall this package
* sudo apt-get remove dnsmasq-logrotate
