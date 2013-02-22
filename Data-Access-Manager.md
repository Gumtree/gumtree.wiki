## Introduction

The data access manager is a core Gumtree API service to retrieving resources(text, image, data object, service object etc) using a uniform resource identifier ([URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier)).  This programming style is known as [resource oriented architecture](http://en.wikipedia.org/wiki/Resource-oriented_architecture), and is commonly used for [RESTful web services](http://en.wikipedia.org/wiki/Representational_state_transfer).

## Using Data Access Manager

```java
import org.eclipse.swt.graphics.Image;
import org.gumtree.core.service.ServiceUtils;
import org.gumtree.service.dataaccess.IDataAccessManager;

// Get data access manager
IDataAccessManager dam = ServiceUtils.getService(IDataAccessManager.class);
// Load an online image into a SWT image object
Image webImage = dam.(URI.create("http://somehost/image.png"), Image.class);
```