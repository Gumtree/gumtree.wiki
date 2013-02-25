```java
import org.gumtree.service.notification.INotificationService;
import org.gumtree.service.notification.support.EmailNotification;

// Create an email notification
EmailNotification notification = new EmailNotification();
notification.setFrom("from@email.com");
notification.setTo("to@email.com");
notification.setSubject("Email Notification Service");
notification.setText("You have been notified by this service.");

// Send the notification
INotificationService service = ServiceUtil.getService(INotificationService.class);
service.send(notification);
```

Available notification:
* **EmailNotification**
* **LogNotification**
* **TwitterNotification**

Multiple notifications can be combined as a single notification via **CompositeNotification**.