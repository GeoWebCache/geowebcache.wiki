## Introduction

`BlobStore` is the interface that handles the actual storage and retrieval of tile images.
The only realization is currently `FileBlobStore`, which stores tiles as single files following a legacy filesystem layout.

There can be one single instance of `FileBlobStore` and the location of the stored tiles is tied to the location of the `geowebcache.xml` configuration file.

This proposal aims to incorporate the following enhancements while maintaining behavioral backwards compatibility with GWC versions prior to 1.8, and minimal API changes:

* Decouple the location of the cache directory and the `geowebcache.xml` configuration file;
* Allow for multiple cache base directories;
* Allow for alternate storage mechanisms than the current `FileBlobStore`;
* Allow for different storage mechanisms to cohexist;
* Allow to chose which "blob store" to save tiles to on a per "tile layer" basis.






