## all(default object)
prerequisites
* [build_all](#build_all)

## build_all
prerequisites 
* [python](#python)
* oldsharedmods
* sharedmods

## python
prerequisites 
* [Modules/python.o](#Modulespythono)
* [$(LDLIBRARY)](#LDLIBRARY)

## Modules/python.o
prerequisites
* $(srcdir)/Modules/python.c
* [$(PYTHON_HEADERS)](#PYTHON_HEADERS)

recipe
* $(MAINCC) -c $(PY_CFLAGS) -o $@ $(srcdir)/Modules/python.c

## $(PYTHON_HEADERS)
* [Include/Python-ast.h](#AST_H)
* Include/Python.h
* Include/abstract.h
* Include/asdl.h
* Include/ast.h
* Include/bitset.h
* Include/boolobject.h
* Include/bytearrayobject.h
* Include/bytes_methods.h
* Include/bytesobject.h
* Include/bufferobject.h
* Include/cellobject.h
* Include/ceval.h
* Include/classobject.h
* Include/cobject.h
* Include/code.h
* Include/codecs.h
* Include/compile.h
* Include/complexobject.h
* Include/descrobject.h
* Include/dictobject.h
* Include/enumobject.h
* Include/errcode.h
* Include/eval.h
* Include/fileobject.h
* Include/floatobject.h
* Include/frameobject.h
* Include/funcobject.h
* Include/genobject.h
* Include/import.h
* Include/intobject.h
* Include/intrcheck.h
* Include/iterobject.h
* Include/listobject.h
* Include/longintrepr.h
* Include/longobject.h
* Include/marshal.h
* Include/metagrammar.h
* Include/methodobject.h
* Include/modsupport.h
* Include/moduleobject.h
* Include/node.h
* Include/object.h
* Include/objimpl.h
* Include/opcode.h
* Include/osdefs.h
* Include/parsetok.h
* Include/patchlevel.h
* Include/pgen.h
* Include/pgenheaders.h
* Include/pyarena.h
* Include/pydebug.h
* Include/pyerrors.h
* Include/pyfpe.h
* Include/pymath.h
* Include/pygetopt.h
* Include/pymem.h
* Include/pyport.h
* Include/pystate.h
* Include/pystrcmp.h
* Include/pystrtod.h
* Include/pythonrun.h
* Include/pythread.h
* Include/rangeobject.h
* Include/setobject.h
* Include/sliceobject.h
* Include/stringobject.h
* Include/structmember.h
* Include/structseq.h
* Include/symtable.h
* Include/sysmodule.h
* Include/traceback.h
* Include/tupleobject.h
* Include/ucnhash.h
* Include/unicodeobject.h
* Include/warnings.h
* Include/weakrefobject.h
* pyconfig.h
* [$(PARSER_HEADERS)](#PARSER_HEADERS)

## $(PARSER_HEADERS)
* Parser/parser.h
* Parser/tokenizer.h

## $(AST_H)
* [$(AST_H_DIR)](#AST_H_DIR)/Python-ast.h

prerequisites
* [$(AST_ASDL)](#AST_ASDL)
* [$(ASDLGEN_FILES)](#ASDLGEN_FILES)

recipe
* [$(ASDLGEN)](#ASDLGEN) -h [$(AST_H_DIR)](#AST_H_DIR) [$(AST_ASDL)](#AST_ASDL)

## $(AST_H_DIR)
* $(srcdir)/Include

## $(ASDLGEN)
* $(srcdir)/Parser/asdl_c.py

## $(AST_ASDL)
* $(srcdir)/Parser/Python.asdl

## $(ASDLGEN_FILES)
* $(srcdir)/Parser/asdl.py
* $(srcdir)/Parser/asdl_c.py

## $(LDLIBRARY)
