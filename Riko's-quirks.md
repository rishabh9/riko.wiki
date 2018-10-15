## ServiceGenerator::rebuildWithUrl(HttpUrl url)
The `ServiceGenerator` class has a `public` method - `rebuildWithUrl(HttpUrl url)`, that allows for easy unit testing of Riko. Hence, this method should only be used when your are developing Riko. Ignore this function, otherwise.

## Constants
Some constants have been declared under the package [`com.github.rishabh9.riko.upstox.common.constants`](https://github.com/rishabh9/riko/tree/master/src/main/java/com/github/rishabh9/riko/upstox/common/constants) that you can make use of in your application development.

## NumberString

Certain endpoints of the Upstox API, returns certain *numeric data* as *empty String* if a value doesn't exists for the same. In a dynamic typed language this may work, but in a strongly typed language like Java, this causes a lot of pain. To support such data, we have the [`NumberString`](https://github.com/rishabh9/riko/blob/35458b02e851c65eae9ba140c1ae1d9e6cffbe46/src/main/java/com/github/rishabh9/riko/upstox/common/converters/NumberString.java) class and a set of [serializers and deserializers](https://github.com/rishabh9/riko/tree/35458b02e851c65eae9ba140c1ae1d9e6cffbe46/src/main/java/com/github/rishabh9/riko/upstox/common/converters), to support it.