# Exposer une resource

CRUD avec pagination.

## 1/4 Modèle
Implémenter l'interface ```PersistentResource``` :
```java
@Getter
@Setter
@ToString(of = {"id", "reference"})
@EqualsAndHashCode(of = {"reference"})
@NoArgsConstructor
@Entity
@Table(name = "order")
public class Order implements PersistentResource<Long> {
    private static final long serialVersionUID = 6434352024112491080L;
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String reference;
}
```

## 2/4 Dépôt
Etendre l'interface ```ResourceRepository```, et ajouter les méthodes selon le besoin ([documentation Spring Data](http://docs.spring.io/spring-data/jpa/docs/current/reference/html/)) :
```java
@Repository
public interface OrderRepository extends ResourceRepository<Order, Long> {
    
    List<Order> findByReferenceIgnoreCase(String reference);
}
```

## 3/4 Service
Etendre la classe ```ResourceService``` :
```java
@Service
public class OrderService extends ResourceService<Order, Long, OrderRepository> {
}
```

## 4/4 Contrôleur
### Si la ressource n'est pas supprimable
Etendre la classe ```ResourceController``` :
```java
@RestController
public class OrderController extends ResourceController<Order, Long, OrderService> {
}
```

### Si la resource est/devient supprimable
Etendre la classe ```DeletableResourceController``` :
```java
@RestController
public class OrderController extends DeletableResourceController<Order, Long, OrderService>{
}
```