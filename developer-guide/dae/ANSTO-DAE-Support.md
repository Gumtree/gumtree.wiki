ANSTO DAE Support is a set of tools for supporting the data acqusition electronics (or known as the histogram server) on ANSTO's neutron beam instruments.

Available Plug-ins:
* [org.gumtree.dae.core](https://github.com/Gumtree/gumtree/tree/master/framework/dae/org.gumtree.dae.core) - common services
* [org.gumtree.dae.server](https://github.com/Gumtree/gumtree/tree/master/framework/dae/org.gumtree.dae.server) - server side support

## Live Data Retriever

```java
// Create a new instance of a retriever
ILiveDataRetriever retriever = new LiveDataRetriever();
// Download a HDF data file from the histogram server with type total histogram xy
URI fileHandle = retriever.getHDFFileHandle("localhost", 8081, HistogramType.TOTAL_HISTO_XY);
```

## DAE Restlet

Examples
http://localhost/dae/rest/image?type=TOTAL_HISTOGRAM_X&scaling_type=LIN&screen_size_x=800&screen_size_y=400