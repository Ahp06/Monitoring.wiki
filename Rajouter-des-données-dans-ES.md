Pour rajouter des données il faut faire une requête sur l’index en question, comme ci-dessous. 
Les données peuvent aussi être au format JSON et construite avec l’API _XContentFactory.jsonBuilder()_.
```java
IndexRequest indexRequest = new IndexRequest("update", "MachineUpdate");
indexRequest.source(myObject) ; 
client.index(indexRequest).actionGet();
```