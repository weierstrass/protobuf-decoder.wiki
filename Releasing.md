#Shipping binaries
Below follow some simple steps for creating shippable releases for the different supported platforms.
## Mac OSX

1. Create .app bundle with binaries and dependencies:

   `$ cmake -DCMAKE_BUILD_TYPE=Release . && make install`

2. Create a DMG with for instance disk utility.