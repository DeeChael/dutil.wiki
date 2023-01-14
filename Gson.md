This utils are about google's Gson
# JOBuilder
Builder to create json object easily
```java
JOBuilder builder = JOBuilder.of();
builder.string("name", "DeeChael") // add string
    .object("detail") // add object with builder
        .number("age", 17) // add number to sub object "detail"
        .number("height", 184) // add number to sub object "detail"
        .done() // back to parent object
    .array("language") // add array with builder
        .array() // add array element
            .string("java") // add string element
            .string("kotlin") // add string element
            .done() // back to parent
        .string("python") // add string element
        .done() // back to parent
    .string("fullname", "Deerio Chaelingo"); // add string
JsonObject object = builder.build(); // build the json object
System.out.println(object); // Print out result
```
Result:
```json
{
    "name": "DeeChael",
    "detail": {
        "age": 17,
        "hieght": 184
    },
    "language": [
        ["java", "kotlin"],
        "python"
    ],
    "fullname": "Deerio Chaelingo"
}
```
It supports these types: string, number, boolean, char, json object, json array, json null\
Except json null, all types have three methods, json object and array an extra one:
```java
builder.[element type](path, element);
builder.[element type](path, element, defaultValue if element is null);
builder.[element type](path, element, predicate, defaultValue if invoking predicate returns false);
```

# JABuilder
WIP

# JOReader
Creating a JOReader from JsonObject
```java
JOReader reader = new JOReader(someJsonObject);
```
It supports these types: string, number, boolean, char, json object, json array
```java
reader.[element type](path); // Will throw exception if path not exists
reader.[element type](path, predicate); // Will throw exception if path not exists or invoking predicate returns false
reader.[element type](path, defualtValue if path not exists); // Won't throw exception if path not exists
reader.[element type](path, predicate, defualtValue if path not exists or invoking predicate returns false); // Won't throw exception if path not exists or invoking predicate returns false
```
Get original JsonObject:
```java
JsonObject jsonObject = reader.original();
```

# JAReader
WIP