Vous pouvez donc manipuler une base de données elasticsearch avec cet utilitaire, il vous suffit de télécharger le zip au lien suivant : https://www.elastic.co/fr/downloads/elasticsearch et de lancer « elasticsearch.bat ». 

Elasticsearch tourne par défaut sur le port 9300 du localhost, à savoir qu’il faut s’y connecter au port 9400, qui est prévu pour la manipulation d’ES. 

Il se peut que votre IDE arrête de fonctionner à cause d’un manque de mémoire disponible, vous pouvez donc configurer la mémoire utilisée par ES en suivant ce tutoriel : https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html. 

**Dépendances maven:** 
```xml
<dependency>
	<groupId>org.elasticsearch</groupId>
	<artifactId>elasticsearch</artifactId>
	<version>6.2.4</version>
</dependency>
<dependency>
	<groupId>org.elasticsearch.client</groupId>
	<artifactId>transport</artifactId>
	<version>6.2.4</version>
</dependency>
<dependency>
	<groupId>org.elasticsearch.plugin</groupId>
	<artifactId>transport-netty4-client</artifactId>
	<version>6.2.4</version>
</dependency>
```
