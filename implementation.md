## Implementing the Framework Roadmap

### Inital Framework Milestones

1. Use and set up an up-to-date [[cross-compiler]]
1. Port LibC++ for the Amiga
1. Convert build scripts to build LibC++ as shared [[libraries]]
1. Add functionality lacking in LibC++ such as LLVM Abstract Data Types from the [[ADT]] directory

### Possible Optimizations and Additions

* Interfaces that don't allow patching of the implementing classes but instead initialize a custom VTable using entries directly from the implementing classes' VTables.  (This is to avoid the need of double-indirection.)
* Reflection using FD files
* Namespaces implemented using directory nesting