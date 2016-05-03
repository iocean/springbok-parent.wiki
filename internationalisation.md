# Internationalisation

Le projet springbok est internationalisé, cela signifie que les traitements et les retours prennent en compte la locale de l'environnement ou celle spécifiée par le client.
La locale par défaut du projet est FRENCH (fr).

## 1/3 Les fichiers de messages
Les fichiers de messages sont à rajouter dans votre projet dans le répertoires ```resources/i18n```.
Les fichiers se nomment ```messages_<LOCALE>.properties```.
Il s'agit de simple fichier de properties clé=valeur. L'encodage est UTF-8.

Exemple : 
messages_fr.properties

```properties
lang.current=Français
hello=Bonjour {0} !
```

messages_en.properties

```properties
lang.current=English
hello=Hello {0} !
```

Le nom du fichier est important. Lorsque le client spécifie une locale dans sa requête http (cf point 3), Spring recherche un fichier avec le suffixe correspondant. Si il ne trouve pas le fichier, il utilise la locale par défaut.

## 2/3 Récupérer un message à partir de sa clé

Vous pouvez utiliser le bean MessageService qui encapsule le bean MessageSource de Spring. Ce service s'occupe de récupérer la locale.

```java
@Autowired
MessageService messageService;
```

```java
messageService.getMessage("lang.current"); // retourne le message traduit correspondant à la clé lang.current
messageService.getMessage("hello", "Francois"); // avec paramètre => sortie Bonjour François ! ou Hello François ! selon la locale choisie
```
## 3/3 Spécifier la locale
Si votre client n'utilise pas la locale française, vous pouvez spécifier la locale à utiliser en renseignant le paramètre ```Accept-Language``` dans le header de votre requête. Le serveur est stateless, il faut donc renseigner ce paramètre dans chaque requête http.

Exemple : 
Accept-Language=en