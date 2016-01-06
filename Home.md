Newer Mono packages for Epel 7
==

Bugs related:
* EPEL's version of Mono is horrendously outdated with lots of vulns https://bugzilla.redhat.com/show_bug.cgi?id=1220138
* Adding mono macros https://bugzilla.redhat.com/show_bug.cgi?id=1295117

Steps:
* build in a copr: https://github.com/tpokorra/mono-epel
* add mono macros to epel-rpm-macros
* build Mono 4.2 stable from Rawhide for Epel7
* build other packages that are in Epel that require mono-core: banshee, dbus-sharp, gdata-sharp, gio-sharp, gkeyfile-sharp, gnome-sharp, gtk-sharp-beans, gtk-sharp2, gtk-sharp3, gudev-sharp, libappindicator-sharp, libgpod-sharp, mono-addins, monodoc, notify-sharp, pinta, taglib-sharp
* add new packages for Epel: nunit