# How to compile mod_amd_thrio with Freeswitch v1.10.7!

This page explains how mod_amd was compiled for FreeSWITCH v1.10.7 

1. Downloaded freeswitch v1.10.7 following instructions and guidelines from https://developer.signalwire.com/freeswitch/FreeSWITCHExplained/Installation/
1. Got the version compiled and installed by specifying a pre configured path using prefix option for configure script
`./configure --prefix=<xxx>` so as to not rewrite the existing default running version of FreeSWITCH on the box.
1. Cloned mod_amd from https://github.com/seanbright/mod_amd and moved it to src/mod/applications/mod_amd/
1. Modified configure.ac file to include mod_amd so it gets included to the configure script
1. Modified build/modules.conf.in file to include mod_amd
1. Run make and make install to compile and install
1. Edit modules.conf.xml to include mod_amd so it gets loaded by default when freeswitch starts up
1. Install amd.conf.xml in the conf directory for defaults

This should get mod_amd running on the instance with defaults

