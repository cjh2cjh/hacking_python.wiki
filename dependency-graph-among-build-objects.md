## all(default object)
build_all

## build_all
depends on 
* python 
* oldsharedmods
* sharedmods

## python
depends on 
* Modules/python.o

## Modules/python.o
depends on
* $(srcdir)/Modules/python.c
* $(PYTHON_HEADERS)


