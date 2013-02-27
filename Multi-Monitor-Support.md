The multi monitor support in Gumtree helps developer to launch or move a workbench to a desirable monitor.

```java
IMultiMonitorManager mmManager = ServiceUtils.getService(IMultiMonitorManager.class);
// Open a new maximised workbench with default perspective on the first monitor
mmManager.openWorkbenchWindow(0, true);
// Open a new maximised workbench on the second monitor
mmManager.openWorkbenchWindow("myPerspectiveId", 1, true);
```