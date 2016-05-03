# Création et envoi de mail

## 1/5 Activer la gestion de mail
Ajouter le profil ```mail``` à l'application :

- Format ```YAML``` :

```yaml
spring:
    profiles.active=mail
```

- Format ```properties``` :

```properties
spring.profiles.active=mail
``` 

## 2/5 Configurer le service
- Format ```YAML``` :

```yaml
spring:
    mail:
        enable: true
        host: smtp.iocean.fr
        user:
        password:
        port: 25
        from: sample@iocean.fr
        replyTo: sample@iocean.fr
        fakeAddress: fpaillet@iocean.fr
        url.logo: static/LogoIOcean.png
```

- Format ```properties``` :

```properties
spring.mail.enable=true
spring.mail.host=smtp.iocean.fr
spring.mail.user=
spring.mail.password=
spring.mail.port=25
spring.mail.from=sample@iocean.fr
spring.mail.replyTo=sample@iocean.fr
spring.mail.fakeAddress=fpaillet@iocean.fr
spring.mail.url.logo=static/LogoIOcean.png
``` 

- La propriété fakeAddress permet de mocker le service d'envoi de mail. Lorsqu'elle est définie, tous les mails partent à destination de cette adresse mail.

- La propriété url.logo permet de définir le chemin vers le fichier logo. Lorsqu'elle est définie, le logo est ajouté dans le layout général des mails. Un logo d'exemple IOcean se trouve dans resources/static/LogoIOcean.png.

## 3/5 Injecter le ```MailService```
```java
import fr.iocean.framework.core.mail.service.MailService;
...

@Service
public class OrderService {

    private final MailService mailService;

    @Autowired
    public OrderService(final MailService mailService) {
        this.mailService = mailService;
    }
    
    ...
}
```

## 4/5 Définir un template
Ajouter un template [Freemarker](http://freemarker.incubator.apache.org/docs/index.html) ```order_shipped.html``` dans ```src/main/resources/templates/```
```html
<#import "layout.html" as layout>

    <@layout.layout subject="${subject}">

    <div>
        <p>
            Bonjour ${user.firstname},
        </p>
        <p>
            Votre commande <strong>${order.reference}</strong> a été expédiée.
        </p>
        <p>
            Merci de votre confiance.
        </p>
    </div>
</@layout.layout>
```

## 5/5 Envoyer un mail 
```java
...

public void sendShippingMail(final Order order, final User user, final List<File> attachments) {
    String subject = String.format("Your order %s has been shipped", order.getReference();

    MimeMessageHelper mimeMessageHelper = mailService.newMessage();
    mailService.setTo(mimeMessageHelper, mailService.getRecipientsFromString(user.getEmail())));
    mailService.setSubject(mimeMessageHelper, subject));
     
    Map<String, Object> templateVars = new HashMap<>();
    templateVars.put("subject", subject);
    templateVars.put("user", user);
    templateVars.put("order", order);
    mailService.setTemplate(mimeMessageHelper, "order_shipped.html", templateVars);      

    attachments.forEach(attachment -> {
        mailService.addFile(mimeMessageHelper, attachment);
    }

    mailService.send(mimeMessageHelper);
}

...
```