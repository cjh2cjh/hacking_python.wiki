I took steps as follow, and encountered an error message: make: *** No rule to make target `libpython2.6.a', needed by `python'.  Stop.

* ./configure
* make -n all

I reviewed the Makefile detail, and really could not find any rule to make the target 'libpythonXXX.a'. I googled around, and it seemed that no one had encountered the same issue as mine?

In the Makefile, it really has a rule for making the target 'libpythonXXX.so'. As a workaround, I regenerated the Makefile by './configure --enable-shared'