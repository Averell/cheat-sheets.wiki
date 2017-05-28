### Convert a Seq[A] to a Map[Int, A] using a value of A as the key in the map
~~~scala
val map: Map[Int, A] = seq.map(a => a.key -> a)(collection.breakOut)
~~~

### Map with only certain keys
https://stackoverflow.com/a/9294903