Version 3.0.0 has multiple breaking changes from 2.x of ml-javaclient-util:

1. All classes previously under com.marklogic.client have been repackaged under com.marklogic.client.ext. This is to greatly reduce the odds of ever having a conflict with a package from the MarkLogic Java Client API. 
1. Java 8 is now required. This is due to version 4.x of the MarkLogic Java Client API requiring Java 8 as well.
1. The DefaultModulesLoader class now uses the REST API to load "asset" modules (non-REST API modules, where REST API modules are options, services, and transforms) instead of XCC.
1. The way modules and schemas are loaded has been overhauled to use a new, flexible FileLoader API that allows for easily customizing how any file is processed - i.e. it's much easier to customize the collections and permissions for a particular file. 