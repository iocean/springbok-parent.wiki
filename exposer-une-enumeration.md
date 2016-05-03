# Exposer une énumération

## 1/2 Implémenter l'interface ```RestEnum```
```java
enum OrderStatus implements RestEnum {
    CREATED("client.application.orderstatus.created"),
    SHIPPED("client.application.orderstatus.shipped"),
    DELIVERED("client.application.orderstatus.delivered");

    private final String i18nKey;

    OrderStatus(String i18nKey) {
        this.i18nKey = i18nKey;
    }

    @Override
    public String getI18nKey() {
        return i18nKey;
    }
}
```
## 2/2 Récupérer l'énumération
Sprinbok expose automatiquement toutes les énumérations implémentant ```RestEnum``` à l'endpoint ```/api/constants```

```http
GET /api/constants
```

```json
...

{
    "OrderStatus":[
        {"lang": "client.application.orderstatus.created", "value": "CREATED"},
        {"lang": "client.application.orderstatus.shipped", "value": "SHIPPED"},
        {"lang": "client.application.orderstatus.delivered", "value": "DELIVERED"}
    ]
}

...
```