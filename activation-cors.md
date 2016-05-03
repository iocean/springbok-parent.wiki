# Activation CORS

Pour activer le mode [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing), et ainsi pouvoir requêter l'API Rest depuis d'autres domaines, ajouter le profil ```cors``` à l'application :

- Format ```YAML``` :

```yaml
spring:
    profiles.active=cors
```

- Format ```properties``` :

```properties
spring.profiles.active=cors
``` 