I took steps as follow, and encountered an error message: 

* ./configure
* make -n all

> make: *** No rule to make target `libpython2.6.a', needed by `python'.  Stop.

I reviewed the Makefile detail, and really could not find any rule to make the target 'libpythonXXX.a'. I googled around, and it seemed that no one had encountered the same issue as me?

In the Makefile, it really has a rule for making the target 'libpythonXXX.so'. As a workaround, I regenerated the Makefile by './configure --enable-shared'

This problem was solved, see [No rule to make target `libpython2.6.a'](https://stackoverflow.com/questions/54304769/no-rule-to-make-target-libpython2-6-a/54307085#54307085).