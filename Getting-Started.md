## Preliminary
Be sure you did [the installation](https://github.com/fennecdb/fennec/wiki/Installation) first before you proceed. 


## Running the Server


Starting fennec is at this moment pretty barebones. This probably will change in the near future. 

To start the server, you have to invoke the Launcher from the jar you build before directly like:

`java -Djava.library.path="/usr/local/share/java/wiredtiger-3.1.0/" -cp "fennec.jar:deps/*" db.fennec.LauncherKt`


## Using the (Java) Client

The API is purposely kept pretty simple for convenience with:
* query - Query for ranges
* insert - Insert multiple points for the same field & namespace, skip existing points
* upsert - Insert multiple points for the same field & namespace, overwrite existing points
* batchInsert - Insert multiple points for multiple fields & namespaces, skip existing points
* batchUpsert - Insert multiple points for multiple fields & namespaces, overwrite existing points
* remove - Remove a range for the same filed & namespace
* removeNamespace - Completely remove a namespace and all its fields

In this example, it is assumed that the server is reachable over localhost under port 64733:

```java
public static void main(String[] args) throws FennecException {
    try (FennecClient client = new FennecClient("localhost", 64733)) {
        client.connect();
        String myField = "my_field";
        String myNamespace = "my_namespace";
        // insert sth
        Instant now = Instant.now();
        client.insert(Collections.singletonList(new FData(1.0, now.toEpochMilli())), myField, myNamespace);

        // do a query
        Instant oneHourAgo = now.minus(1, ChronoUnit.HOURS);
        client.query(new FSelection(myField, myNamespace, new InRange(oneHourAgo.toEpochMilli(), now.toEpochMilli())).toQuery());

    } catch (IOException e) {
        // to handle
    }
}


```
