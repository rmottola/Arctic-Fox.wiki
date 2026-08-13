

As a guide, read the standard Unix instructions:

[Unix Build Instructions](https://github.com/rmottola/Arctic-Fox/wiki/Build-Instructions-Unix-(*BSD,-GNU-Linux,-MacOS))


See Also:

Pale Moon references:
* [Pale Moon Linux instructions](http://developer.palemoon.org/build/linux/)
* [Pale Moon Windows instructions](http://developer.palemoon.org/build/windows/)

TenFourFox reference:
* [How To Build TenFourFox with MacPorts](https://github.com/classilla/tenfourfox/wiki/HowToBuildFPR)

## Tests

TenFourFox suggested JS Jit test:
`cd js/src/jit-test/`
`./jit_test.py -f ../../../obj-x86_64-pc-linux-gnu/dist/bin/js`

Or:
`js/src/jit-test/jit_test.py -f obj-x86_64-pc-linux-gnu/dist/bin/js`

Fails for module StringIO



