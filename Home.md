# ODBC-Driver Framework
## Introduction
Imagin you have a giant recodset organized in a binary data file.
And you have to analyze the data. Wouldn't it be great to use standard programs like Mathlab, Mathematika or Excel? All this tools comes with a ODBC bridge to connect to some kind of database and select just the required data.

This project ist to build your own ODBC driver. All you have to do is: implement access to the data via a subclass of *CTable*.

## Requirements
- lex/yacc (flex/bison)
- Qt library
- ORBACUS corba middleware (optional)
- stdlib

## TODO:
- installer for the driver
- index fast access to CTable