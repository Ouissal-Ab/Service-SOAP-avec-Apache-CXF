# TP : Service web SOAP avec Apache CXF



## Objectif du TP

L'objectif de ce TP est de créer un service web SOAP en Java avec Apache CXF. Le service propose deux opérations, `SayHello` et `FindPerson`, décrites par un WSDL généré automatiquement. Il est testé avec Postman et avec un client Java, puis sécurisé avec WS-Security (UsernameToken) afin que seuls les utilisateurs authentifiés puissent l'appeler.

## Captures d'écran

### 1. Test de l'opération SayHello

La requête SOAP envoie le nom `Ouissal` à l'adresse `/services/hello`. Le serveur répond `200 OK` avec le message `Bonjour, Ouissal`.

![Test SayHello](Screenshots/Image1.png)

### 2. Test de l'opération FindPerson

La requête envoie l'identifiant `P-001`. Le serveur renvoie un objet `Person` converti en XML par JAXB : `Ada Lovelace`, 36 ans.

![Test FindPerson](Screenshots/Image2.png)

### 3. Exécution du client Java

`ClientDemo` lit le WSDL et appelle les deux opérations du service. La console affiche `Bonjour, ClientJava` et `Ada Lovelace`, et le programme se termine sans erreur.

![Client Java](Screenshots/Image3.png)

### 4. Accès sécurisé avec un mot de passe correct

La requête est envoyée à `/services/hello-secure` avec l'utilisateur `student` et le mot de passe `secret123`. Le serveur accepte l'authentification et répond `200 OK`.

![Mot de passe correct](Screenshots/Image4.png)

### 5. Accès sécurisé avec un mot de passe incorrect

La requête contient le mot de passe `faux`. Le serveur refuse l'accès et renvoie une erreur `500` avec une SOAP Fault `SecurityError`.

![Mot de passe incorrect](Screenshots/Image5.png)

### 6. Accès sécurisé sans token

La requête ne contient aucun UsernameToken. Le serveur la refuse aussi avec une erreur `500`, ce qui montre que l'authentification est obligatoire.

![Sans token](Screenshots/Image6.png)

## Conclusion

Ce TP m'a permis de créer, publier et tester un service web SOAP avec Apache CXF, puis de le protéger avec WS-Security. En