## TL;DR (for now)

A fluent mailing library that uses a responsive container to generate email body content. The container template is based on efforts of [RespMail](https://github.com/charlesmudy/responsive-html-email-template) by [Charles Memud](http://charlesmudy.com/). Container template as of Jan 2016.

```cs
Mailer.Create()
    .From("me@.com")
    .To("you@.com")
    .Subject(subject)
    .Body("Hello")
    .Send();
```

```xml
<system.net>
  <mailSettings>
    <smtp from="from@yourdomain.com" deliveryMethod="Network">
      <network userName="userName@yourdomain.com" password="password_for_userName"
               host="smtp.yourdomain.com" port="25" />
    </smtp>
  </mailSettings>
</system.net>
```