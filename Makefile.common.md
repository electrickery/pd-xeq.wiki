In Makefile.common, line 107, the "generic rule for control externals" specifies the link receipy for each executable. The '$<' at the and attached the source file, which somehow resulted in multiple definition of the functions.

Other issues:
* fix PD_DIR
* fix '-export-dynamic' in the LFLAGS definition -export_dynamic is not supported anymore.
* specify SHELL=/bin/bash as extra argument to make to prevent the '[[' error. (This is to update the build_counter).