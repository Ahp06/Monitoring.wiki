La classe utilisée pour effectuer des recherches est _SearchResponse_, il faut toujours spécifier l’index dans lequel nous voulons effectuer la recherche ainsi que le type de l’index. 
La requête peut être complexe, vous pouvez limiter le nombre de résultats et ordonner les résultats. Ici je trie par date de manière descendante, et ne récupère qu’un élément.
```java
SearchResponse response = client.prepareSearch("update").setTypes("MachineUpdate")
			   .setQuery(QueryBuilders.matchAllQuery())
     			   .setSize(1)
                           .addSort("time", SortOrder.DESC).get();

SearchHits hits = response.getHits();
```
Chaque résultat de la requête est un Hit, que l’on peut traiter, ici par exemple nous récupérons la valeur du champ « Time » d’un Hit. 
```java
hits.getAt(0).getSourceAsMap().get("time").toString();
```
Une proposition d’une manière pour compter le nombre de documents : 
```java
SearchResponse response = client.prepareSearch("update").setTypes("MachineUpdate")
				.setQuery(QueryBuilders.matchAllQuery()).setSize(0).get();

SearchHits hits = response.getHits();
long hitsCount = hits.getTotalHits();
```