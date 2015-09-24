
## DB REFERENCE

Master Table: 

    [
    {
        "_id": ObjectId("56039f64990b1b67be000000"),
        "isActive":false,
        "latitude":-66.751149,
        "longitude":114.595133,
        "created_timestamp":1333065600000,
        "last_sensed_timestamp":1333065600000,
        "cleared_timestamp":1333065600000,
        "temperature":28.9385, //latest values
        "humidity":44, //latest values
        "fill":"70"  //latest values
    }
    ]

Sensor Table:

    [
    {
         "_id":"55e5e26c3dc3edcf54283569", // This is entry id
        "binId": ObjectId("56039f64990b1b67be000000"),
        "temperature":28.9385,
        "humidity":44,
        "fill":"70",
        "timestamp":1333065600000

    }
    ]

  