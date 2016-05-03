# Implémenter un test d’intégration

## 1/2 Etendre la classe ```IntegrationTest```
```java
import fr.iocean.framework.test.integration.IntegrationTest;
...

@SpringApplicationConfiguration(classes = Application.class)
public class OrderIntegrationTest extends IntegrationTest {
}
```

où Application.class est le point d'entrée d'application Spring.
exemple dans le projet sample: SpringbokSampleApplication.class

## 2/2 Ajouter un test
```java
...

@Test
public void getOne_nonExistingOrder_returnsHttpNotfound() throws Exception {                
     mockMvc
        .perform(get("/api/orders/-15")
        .contentType(MediaType.APPLICATION_JSON))
        .andExpect(status().isNotFound());
}

...
```