ElasticsearchUtil sert d’utilitaire pour se connecter à une instance d’Elasticsearch existante, et manipuler la base de données. 
A partir des versions > 5.x d’ES il est préconisé d’utiliser la classe TransportClient pour initialiser une connexion (mais cela est prévu de disparaître totalement pour la version 8.x). 

``Settings settings = Settings.builder()
.put("cluster.name", "myClusterName").build();
TransportClient client = new PreBuiltTransportClient(settings);``

``https://github.com/Ahp06/Monitoring/blob/6847afb50a7726ff20f155ad2201251c4f6a6474/src/main/java/fr/uha/ensisa/projet2A/monitoring/ElasticSearchUtil.java#L37``
