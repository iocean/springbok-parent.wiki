# Gestion des autorisations

Les autorisations Springbok sont gérées sur 2 niveaux :
* Les utilisateurs ont un ou des profils
* Un profil a un ou plusieurs droits

## Modèle de données

![Modèle physique](http://img11.hostingpics.net/pics/531657credentials.png)

## Ajouter un nouveau droit
### 1/4 Ajouter un profil
```sql
INSERT INTO profil(id, label, active) VALUES (1, 'SALES_MANAGER', true);
```

### 2/4 Ajouter un droit 
```sql
INSERT INTO credential(id, label) VALUES (1, 'VALIDATE_ORDER');
```

### 3/4 Affecter le droit au profil
```sql
INSERT INTO profil_credential(id, profil_id, crendential_id) VALUES (1, 1, 1);
```

### 4/4 Affecter le profil à un utilisateur
```sql
INSERT INTO profil_account(id, account_id, profil_id) VALUES (1, 1, 1);
```
