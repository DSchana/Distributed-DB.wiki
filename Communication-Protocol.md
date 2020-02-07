* [Payload](#payload)
* [Commands](#commands)
* [Serialization](#serialization)

This page outlines the standard for sending messages between different implementations of DDB. Messages are case sensitive and should be sent as a JSON string with the form:

```
{
    "command": <command>,
    "payload": <payload>
}
```

## Payload
The payload can be either a single valid object or an array of valid objects. Single object implies the command is to be executed with the one object provided. An array of objects imply the command is to be executed, independently, on each valid object in the array.

The payload object will take the form
```
{
    ...
    "payload": {
        "key": <key of value>
        "value": <object to store serialized to a string>
    }
    ...
}
```

#### Note: Not all commands will need a "value" entry, only commands marked "Needs Value" should check if the payload has "value".

See the section on [serialization](#serialization) for information on how to serialize and de-serialize data.

## Commands
### insert (Needs Value)
Store a new key value pair

### get
Get value at specified key

### delete
Delete value at specified key

### find
Check if specified key exists

### update (Needs Value)
Update the value of existing key

### upsert (Needs Value)
Update the value of key if it exists, create a new entry in the store if key does not exist

### clear
Remove all key value pairs

### count
Get number of key value pairs stored

## Serialization
### Primitive Types
Primitive types include `int`, `float`, `char`, `string`, etc. These types should be serialized as a simple string.

Ex.
(int) 12 -> "12" \
(float) 3.14 -> "3.14"