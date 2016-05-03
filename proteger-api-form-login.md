# Protéger l'API en form login

Fourni une authentification avec un couple login/mot de passe, avec [protection CSRF](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)).

## Configuration

###  1/2 : Ajouter la classe de configuration suivante :
```java
import fr.iocean.framework.security.authentication.form.FormAuthentication;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SecurityConfiguration extends FormAuthentication {
}
```

### 2/2 : Fournir les propriétés nécessaires
- Format ```YAML``` :

```yaml
api:
    root.path=/api
authentication:
    endpoint=/authentication
    logout.endpoint=/logout
    session.timeout=300
    username.parameter=username
    password.parameter=password
```

- Format ```properties``` :

```properties
api.root.path=/api

authentication.endpoint=/authentication
authentication.logout.endpoint=/logout
authentication.session.timeout=300
authentication.username.parameter=username
authentication.password.parameter=password
```

## Workflow
Avec, par exemple, les paramètres ci-dessus, le workflow d'authentification est le suivant : 

### 1/3 : Log In
```http
POST /api/authentication  
username=john  
password=123456
```

=> retourne un token CSRF dans le header :   
X-CSRF-TOKEN : ${tokenCSRF}

### 2/3 : Requête
On utilise le token CSRF renvoyé par chaque requête pour chacune des nouvelles requêtes  
```http
X-CSRF-TOKEN : ${tokenCSRF}  
GET /api/users
```

### 3/3 : Log Out
```http
X-CSRF-TOKEN : ${tokenCSRF}  
GET /api/logout
```