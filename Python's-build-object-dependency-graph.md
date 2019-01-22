# Dependency graph among build objects within 'Makefile'
all(default object) ---> build_all

build_all ---> python 

build_all ---> oldsharedmods

build_all ---> sharedmods

python ---> Modules/python.o

python ---> 

Modules/python.o ---> $(srcdir)/Modules/python.c