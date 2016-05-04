# Exposer une recherche

Le projet core utilise Spring Data permettant de créer un repository facilement. [(cf créer un repository)][1].
Il est possible d'écrire des requêtes "custom" dans votre interface repository en utilisant l'annotation @Query.
Cependant, ce mécanisme ne permet pas de gérer des requêtes dynamiques comme c'est le cas pour une recherche multi critères optionnels. Pour cela, Spring propose un mécanisme de repository Custom.

Vous pouvez trouver dans le projet sample un exemple sur la resource User. C'est cet exemple que nous illustrons ici.

[1]:http://docs.spring.io/spring-data/jpa/docs/current/reference/html

## 1/3 Faire un RepositoryCustom
Il s'agit d'une interface qui exposera toutes vos méthodes customs. Nous rajoutons donc une méthode de recherche qui prend en paramètre un bean contenant les paramètres de recherches ainsi qu'un objet Pageable pour gérer la pagination.

La nomenclature est importante pour permettre à Spring de trouver l'implémentation.
Votre interface se nomme ```ResourceNameRepositoryCustom```

```java
import fr.iocean.sample.api.user.model.User;
import fr.iocean.sample.api.user.model.UserSearch;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;

import java.util.List;

/**
 * Defines all custom methods for user entity.
 */
public interface UserRepositoryCustom {

    PageImpl<User> search(Pageable pageable, UserSearch searchBean);
    
}
```
## 2/3 Faire l'implémentation de votre interface
Ecrire une classe implémentant votre interface Custom. Cette classe hérite de ```AbstractResourceRepository```.
Cette classe permet de récupérer l'entityManager ainsi que la session Hibernate et fournit les méthodes ```createSearchCriteria``` et ```createSearchResult```.

Là aussi, la nomenclature est importante. Votre classe se nomme ```ResourceNameRepositoryImpl```.

Il ne vous reste qu'à implémenter la méthode ```search``` et écrire votre requête de recherche en utilisant l'API Criteria d'Hibernate permettant d'écrire une requête dynamique.
La query Hibernate se récupère en appelant la méthode ```createSearchCriteria```.
La méthode ```createSearchResult``` retourne le résultat paginé sous la forme d'un ```PageImpl```

```java
import fr.iocean.framework.core.resource.repository.AbstractResourceRepository;
import fr.iocean.sample.api.user.model.User;
import fr.iocean.sample.api.user.model.UserSearch;
import org.apache.commons.lang3.StringUtils;
import org.hibernate.Criteria;
import org.hibernate.Query;
import org.hibernate.criterion.Criterion;
import org.hibernate.criterion.Junction;
import org.hibernate.criterion.MatchMode;
import org.hibernate.criterion.Projections;
import org.hibernate.criterion.Restrictions;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;

import java.util.List;

public class UserRepositoryImpl extends AbstractResourceRepository<User> implements UserRepositoryCustom{
    
    @Override
    protected Class<User> getEntityClass() {
        return User.class;
    }

    @Override
    public PageImpl<User> search(Pageable pageable, UserSearch searchBean) {
        Criteria query = createSearchCriteria(pageable);
        query.setResultTransformer(Criteria.DISTINCT_ROOT_ENTITY);
        constructQuerySearch(query, searchBean);
        Long count = count(searchBean);
        return createSearchResult(pageable, query, count);
    }
    
    private Long count(UserSearch searchBean) {
        Criteria query = getSession().createCriteria(entityClass).setProjection(Projections.countDistinct("id"));
        constructQuerySearch(query, searchBean);
        return (Long) query.uniqueResult();
    }

    private void constructQuerySearch(Criteria query, UserSearch searchBean) {

        if (searchBean.enabled != null) {
            query.createAlias("account", "account", JoinType.INNER_JOIN);
            query.add(Restrictions.eq("account.enabled", searchBean.enabled));
        }

        Junction or = null;
        if (searchBean.firstOrLastName != null && searchBean.firstOrLastName) {
            or = Restrictions.disjunction();
            query.add(or);
        }

        if (StringUtils.isNotBlank(searchBean.firstName)) {
            Criterion r = Restrictions.ilike("firstName", searchBean.firstName, MatchMode.ANYWHERE);
            if (searchBean.firstOrLastName != null && searchBean.firstOrLastName) {
                or.add(r);
            } else {
                query.add(r);
            }
        }

        if (StringUtils.isNotBlank(searchBean.lastName)) {
            Criterion r = Restrictions.ilike("lastName", searchBean.lastName, MatchMode.ANYWHERE);
            if (searchBean.firstOrLastName != null && searchBean.firstOrLastName) {
                or.add(r);
            } else {
                query.add(r);
            }
        }
    }

}
```
## 3/3 Utiliser votre repository

Faire hériter votre interface repository de votre interface custom. Vous pouvez à présent injecter votre bean repository est profiter des méthodes apportées par Spring data ainsi que de vos méthodes custom dont la recherche fat partie.

```java
import fr.iocean.framework.security.repository.UserDetailsRepository;
import fr.iocean.sample.api.user.model.User;

public interface UserRepository extends UserDetailsRepository<User, Long>, UserRepositoryCustom {
}

```

```java
import fr.iocean.framework.core.resource.service.ResourceService;
import fr.iocean.sample.api.user.model.User;
import fr.iocean.sample.api.user.model.UserSearch;
import fr.iocean.sample.api.user.repository.UserRepository;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

@Service
public class UserService extends ResourceService<User, Long, UserRepository> {

    public UserSearch createSearchBeanFromRequest(Boolean active, String firstName, String lastName, Boolean firstOrLastName) {
        UserSearch searchBean = new UserSearch();
        searchBean.enabled = active;
        searchBean.firstName = firstName;
        searchBean.lastName = lastName;
        searchBean.firstOrLastName = firstOrLastName;

        return searchBean;
    }

    public Page<User> search(Pageable pageRequest, UserSearch searchBean) {
        return repository.search(pageRequest, searchBean);
    }
    
}

```

La Classe ```PageUtils``` permet d'initialiser l'objet ```Pageable``` à partir des paramètres de la requête.

```java
@RestController
@RequestMapping(value = API_ROOT_PATH + "/users")
public class UserController extends UserDetailsController<User, Long, UserService> {
    
    @PreAuthorize("hasRole('VIEW')")
    @RequestMapping("search")
    public Page<User> search(
            @RequestParam(value = "active", required = false) Boolean active,
            @RequestParam(value = "firstName", required = false) String firstName,
            @RequestParam(value = "lastName", required = false) String lastName,
            @RequestParam(value = "firstOrLastName", required = false, defaultValue = "false") Boolean firstOrLastName,
            @RequestParam(value = "pageNumber", required = false, defaultValue = DEFAULT_PAGE_NUMBER) String pageNumber,
            @RequestParam(value = "pageSize", required = false, defaultValue = DEFAULT_PAGE_SIZE) String pageSize,
            @RequestParam(value = "direction", required = false, defaultValue = DEFAULT_PAGE_DIRECTION) String direction,
            @RequestParam(value = "properties", required = false, defaultValue = DEFAULT_PAGE_PROPERTIES) String... properties
    )
            throws JsonProcessingException, PageRequestException {
        Pageable pageRequest = PageUtils.newPageable(pageNumber, pageSize, direction, properties);

        UserSearch searchBean = service.createSearchBeanFromRequest(active, firstName, lastName, firstOrLastName);

        return service.search(pageRequest, searchBean);

    }
}
```

## 2 Pagination et fetch multiple
Avec l'implémentation de base, vous aller rencontrer des problèmes de pagination lorsque votre besoin nécessite un fetch sur une liste.
En effet, le système de pagination utilise deux requêtes successives :
* 1. Un count qui effectue un distinct sur l'id côté sql.

* 2. La requête principale qui remonte les données puis effectue un DISTINCT_ROOT_ENTITY  (```query.setResultTransformer(Criteria.DISTINCT_ROOT_ENTITY)```) afin d'éviter les doublons d'entités. En effet une requête avec un fetch sur une liste va remonter autant de lignes que d'éléments fetchés dans la liste. Ce distinct s'effectue côté Java une fois que les données ont été récupérées de la base.

Le problème c'est que le infos de dénombrement des entités sont faussées par le fait que plusieurs lignes remontées de la base sont mergées en une seule côté Java.
Exemple :
Une entité A qui possède une liste d'entités B.
```java
@Entity
public class A extends LongIdPersistentResource {
    
    @OneToMany
    private List<B> tests;
    
}
```

En base, nous avons :
* une entité A1 qui possède B1 et B2.
* une entité A2 qui possède B3 et B4.

Nous faisons un requête qui remonte les objets de type A, paginés dans un page de taille 2.
1. Le count sql sur l'entité A dénombre deux objets distincts (A1 et A2). Nous aurons donc une page avec 2 éléments.

2. La requête principale sur l'entité A qui fetch les éléments B de A.
Comme nous voulons une page de taille 2, la requête va contenir un ```limit 2```.
Seulement en fetchant les éléments B de A, nous allons remonter les 2 lignes suivantes :
* (A1 B1)
* (A1 B2)

Puis le distinct root entity coté Java transforme cela en une seule entité A1 (B1, B2).

Problème : Nous n'avons plus qu'un seul élément dans notre page au lieu des deux.

Pour palier ce problème nous passons par une requête intermédiaire qui effectue la recherche en base de données mais SANS effectuer de fetch. Cette requête remonte uniquement les identifiants des entités qui matchent avec la recherche. Puis on effectue une nouvelle requête pour remonter les entités qui matchent avec les ids remontés. Sur cette dernière requête, on peut faire les fetchs sans problème.

Voici un exemple d'override de la méthode search dans votre repository custom gérant les problématiques de fetch.

Les méthodes ```createProjectionList``` et ```extractIds``` sont disponibles dans la classe ```AbstractResourceRepository``` du framework.

```java
@Override
    public PageImpl<User> search(Pageable pageable, UserSearch searchBean) {
        Criteria query = createSearchCriteria(pageable);
        // Projection afin de remonter l'id et les propriétés sur lesquelles on fait le sort.
        ProjectionList projectionList = createProjectionList(pageable);
        query.setProjection(Projections.distinct(projectionList));

        // construction classique de la requête MAIS SANS FETCH
        constructQuerySearch(query, searchBean);

        // 1ère requête pour compter le nombre de résultats
        Long count = count(searchBean);

        if (pageable.getSort() != null) {
            addOrder(query, pageable);
        }
        
        // 2e requête qui remonte les ids des entités qui matchent les critères
        PageImpl ids = new PageImpl<>(query.list(), pageable, count);

        //3e requête qui remonte les entités avec restriction sur les ids trouvés. Cette requête peut faire les fetch.
        Criteria mediaPlanQuery = getSession().createCriteria(entityClass);
        mediaPlanQuery.setResultTransformer(Criteria.DISTINCT_ROOT_ENTITY);

        PageImpl<User> page;
        if (ids.hasContent()) {
            mediaPlanQuery.add(Restrictions.in("id", extractIds(ids)));
            mediaPlanQuery.createAlias("tests", "tests", JoinType.LEFT_OUTER_JOIN);
            mediaPlanQuery.setFetchMode("tests", FetchMode.JOIN); // FETCH

            page = createSearchResult(pageable, mediaPlanQuery, count);
        }
        else {
            page = new PageImpl<>(new ArrayList<>(), pageable, count);
        }

        return page; // retourne la page contenant les entités paginées avec les sous entités fetchées
    }
```