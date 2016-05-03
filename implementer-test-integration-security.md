# Implémenter un test d’intégration avec ```sprinbok-security``` d’activé

## 1/2 Etendre la classe ```SecuredIntegrationTest```
```java
import fr.iocean.framework.test.integration.SecuredIntegrationTest;
...

@ContextConfiguration(classes = Application.class)
public class OrderIntegrationTest extends SecuredIntegrationTest {
}
```

## 2/2 Ajouter un test
```java
...

@WithMockUser(roles = "USER")
@Test
public void userWithoutAdminPermissions_deleteOrder_returnsHttpForbidden() throws Exception {
    mockMvc
        .perform(delete("/api/orders/1")
        .contentType(MediaType.APPLICATION_JSON))
        .andExpect(status().isForbidden());
}

...
```