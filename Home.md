# Introduction

**ProtoToJson** is a tool to decode and view binary protobuf messages as readable JSON.

It is able to decode any message, provided a descriptor of its protobuf schema was put into its cache.

![](https://i.imgur.com/82keZOg.png)![](https://i.imgur.com/EcrpK72.png)

# Descriptor cache

In order to decode protobuf messages, the tool uses protobuf descriptor files which have to be provided in its cache, located at
```
%LOCALAPPDATA%\ProtoToJson\descriptorCache
```

Such descriptor files `foo.desc` can be obtained by executing
```
protoc --descriptor_set_out foo.desc foo.proto
```
on the protobuf schema `foo.proto`. However, this requires the [protobuf compiler protoc](https://developers.google.com/protocol-buffers) to be installed.

# Developer API

The module exports the package
```
org.ubisoft.uplay.prototojson.pub.api;
```
which contains an API `ProtoToJson.java` that can be used as Java library as well. An example usage could be:
```java
DescriptorCache cache = DescriptorCache.fromDirectory(Path.of("descriptorCache"));
ProtoToJson protoToJson = ProtoToJson.fromCache(cache);
 
String json = protoToJson.toJson(Path.of("someProtoMessage.message"));
```