ElasticsearchUtil sert d’utilitaire pour se connecter à une instance d’Elasticsearch existante, et manipuler la base de données. 
A partir des versions > 5.x d’ES il est préconisé d’utiliser la classe TransportClient pour initialiser une connexion (mais cela est prévu de disparaître totalement pour la version 8.x). 

```java
Settings settings = Settings.builder().put("cluster.name", "myClusterName").build();
TransportClient client = new PreBuiltTransportClient(settings);
``` 