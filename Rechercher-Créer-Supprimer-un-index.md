Pour pouvoir remplir la base de données il faut d’abord y mettre un index, se comportant comme le tout premier objet d’un certain type. 

```java
IndicesExistsResponse response = client.admin().indices().prepareExists("update")
				.get(TimeValue.timeValueSeconds(1));
```

La classe _IndicesExistsResponse_ permet de rechercher un index, et de vérifier son existence avec la méthode _prepareExists(monindex)_. 

La création d’index peut se faire de plusieurs manières : 
-	En spécifiant une source souvent au format JSON : _setSource(myJSON)_
-	En utilisant une API d’elasticsearch : _XContentFactory_ qui permet de créer son objet JSON 
