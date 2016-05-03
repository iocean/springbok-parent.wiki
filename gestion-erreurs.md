# Gestion des erreurs

Nous allons différencier deux types d'erreurs, les erreurs "serveur" et les erreurs "client"

## Les erreurs serveurs
Il s'agit d'erreurs le plus souvent critiques qui n'ont pas été géré par le développeur.
Si une exception n'est pas gérée par le développeur, le serveur renvoie une erreur 500. Le client est alors redirigé vers une page d'erreur et il peut afficher la stacktrace de l'exception.

Vous pouvez cependant gérer le status de retour de vos exceptions en utilisant l'annotation ```@ResponseStatus```.

```java
@ResponseStatus(HttpStatus.<VOTRE_CODE>)
public class MyException extends RuntimeException {
    public MyException(String message) {
        super(message);
    }
}
```

### Rappel 1 : 
Utiliser les RuntimeException qui ne nécessite pas forcement d'être géré par l'appelant.
Penser à utiliser les annotations ```@ControllerAdvice```et ```@ExceptionHandler```de Spring afin de gérer le comportement de votre exception avant la réponse au client.

### Rappel 2 : 
Les RuntimeException sont rollback par défaut par Spring à la fin de la transaction. Les Checked Exceptions ne le sont pas !!!! Donc si vous créer une exception qui hérite de Exception, il vous faut gérer les rollback à la main.
```@Transactional(rollbackFor = <Votre_Exception>)```

## Les erreurs client
Lorsque les erreurs proviennent des informations envoyées par le client, nous renvoyons des erreurs au statut 4XX.

### Validation des données et retours 412
Les données sont validées par le framework en utilisant Hibernate validator. Si l'objet posté par le client est invalie, le serveur retourne une réponse au statut 412 et le body de la réponse contient un tableau des erreurs de validation.
Les messages d'erreurs sont automatiquement traduits par le serveur (cf internationalisation)

=> Retours d'un post user non valide
```json
{  
   "message":null,
   "bindingResult":[  
      {  
         "codes":[  
            "NotBlank.user.name",
            "NotBlank.name",
            "NotBlank.java.lang.String",
            "NotBlank"
         ],
         "arguments":[  
            {  
               "codes":[  
                  "user.name",
                  "name"
               ],
               "arguments":null,
               "defaultMessage":"name",
               "code":"name"
            }
         ],
         "defaultMessage":"ne peut être vide",
         "objectName":"user",
         "field":"name",
         "rejectedValue":"",
         "bindingFailure":false,
         "code":"NotBlank"
      }
   ]
}
```

Si vous devez envoyer un message custom au client pour lui signifier une erreur globale, utiliser le bean ```RestExceptionService```qui permet de retourne le message traduit dans une réponse au statut 412.

```java
@Autowired
RestExceptionService restExceptionService;
```

```java
restExceptionService.throwRestException("error.key", "toto");
```

=> Produit une réponse au status 412
```json
{"message":"La valeur toto est invalide","bindingResult":null}
```