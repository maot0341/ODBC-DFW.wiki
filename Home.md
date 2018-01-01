# ODBC-Driver Framework
## Introduction
Imagin you have a giant recodset organized in a binary data file.
And you have to analyze the data. Would'nt ist be great to use standard programs like Mathlab, Mathematika or Excel? All this tools comes with a ODBC bridge to connect to some kind of database and select just the required data.

This project ist to bild your own ODBC driver. All you have to do is at least: implement access to the data via a subclass of *CTabele*.

## Requirements
- Qt library
- ORBACUS corba middleware (optional)
- stdlib

## TODO:
- installer for the driver
- index fast access to CTable