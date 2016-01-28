This helps me to prevent mistakes when releasing new versions.

Release:

1. Check version in openscap_daemon/version.py
1. git tag; git push --tags
1. cd build; make package_source
1. python setup.py sdist
1. upload the tarball to github release

GitHub issues:

1. Mark the appropriate milestone as finished
1. Make sure there is another milestone for the next version and that it is the default milestone

Mailing list:

1. announce it on the open-scap mailing list

Fedora:

1. Build for rawhide
1. Build and push bodhi updates

Version bump:

1. openscap_daemon/version.py
