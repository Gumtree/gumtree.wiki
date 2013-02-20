## High Level Architecture

Gumtree is written in [Java](http://en.wikipedia.org/wiki/Java_%28programming_language%29).  Java is an object oriented language that runs on the [Java Virtual Machine] (http://en.wikipedia.org/wiki/Java_virtual_machine) (JVM).  This enables the execution of Gumtree on major operating systems without code modification.

Gumtree adopts a Java dynamic module system, called [OSGi](http://en.wikipedia.org/wiki/OSGi), to be the runtime system on top of JVM.  The OSGi system supports plug-in architecture, which allows Java applications to be assembled by different modules.  The dynamic behaviour of this module system enables modules to be turned on or off while the application is running.  Gumtree uses the [Equinox](http://www.eclipse.org/equinox/) implementation of OSGi system.

OSGi is a service oriented platform that provides an environment for plug-in to register and to use services from other plug-ins.  Service in OSGi is simple a plain Java object ([POJO](http://en.wikipedia.org/wiki/POJO) )with well defined interface (contract).

The desktop version of Gumtree is built on the [Eclipse Rich Client Platform](http://wiki.eclipse.org/Rich_Client_Platform) (RCP).  Eclipse RCP is a set of graphica user interface plug-ins that runs on top of the OSGi system.  It provides a native look-and-feel workbench container, with lots of additional features like window docking, file editing and help system support.

On the server side, Gumtree uses [Jetty](http://www.eclipse.org/jetty/) web server to serve HTTP requests.  It combines with [Restlet](http://www.restlet.org/) for [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) style web service support and [Vaadin](https://vaadin.com/home) for creating [Rich Internet Applications](http://en.wikipedia.org/wiki/Rich_Internet_application) (RIA).