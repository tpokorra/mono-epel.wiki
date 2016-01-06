Newer Mono packages for Epel 7
==

Bugs related:
* EPEL's version of Mono is horrendously outdated with lots of vulns https://bugzilla.redhat.com/show_bug.cgi?id=1220138
* Adding mono macros https://bugzilla.redhat.com/show_bug.cgi?id=1295117

Steps:
* build in a copr: https://github.com/tpokorra/mono-epel
* add mono macros to epel-rpm-macros
* build Mono 4.2 stable from Rawhide for Epel7
* add new packages for Epel: nunit which replaces mono-nunit, which is required to build gdata-sharp and libappindicator (and probably others)
    F23 srpm builds fine on Epel7
* build other packages that are in Epel that require mono-core (moezroy maintains most of them for Epel7):
 * https://admin.fedoraproject.org/pkgdb/package/rpms/mono-zeroconf/ 
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gtk-sharp2/ 
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gtk-sharp3/ (elsupergomez)
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/mono-addins/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gio-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gkeyfile-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/libgpod/
    F23 srpm needs adjustment to build with Mono
 * https://admin.fedoraproject.org/pkgdb/package/rpms/dbus-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/dbus-sharp-glib/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gtk-sharp-beans/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gudev-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/libappindicator/ (ohaessler)
    F23 srpm builds fine on Epel7 (requires nunit)
 * https://admin.fedoraproject.org/pkgdb/package/rpms/pinta/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/libyui-bindings/ (besser82)
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gdata-sharp/
    needed some modifications for the F23 srpm. actually it is a FTBFS in F23: https://bugzilla.redhat.com/show_bug.cgi?id=1296095
 * https://admin.fedoraproject.org/pkgdb/package/rpms/gnome-sharp/
    needed some modifications for the F23 srpm. actually it is a FTBFS in F23: https://bugzilla.redhat.com/show_bug.cgi?id=1296105
 * https://admin.fedoraproject.org/pkgdb/package/rpms/taglib-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/notify-sharp/
    F23 srpm builds fine on Epel7
 * https://admin.fedoraproject.org/pkgdb/package/rpms/banshee/
    F23 srpm needs adjustment for gnome-desktop3-devel
