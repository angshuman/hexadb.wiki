# Relationships

HexaDb considers JSON as a linked-document between objects. Every individual object can be linked to another simply by being referred through the id or by being in the body.

To demonstrate this, let us consider the following scenario. A building has two rooms. Each room has two different types of sensors. This is represented by the following document. The scenario is intentionally kept small for simplicity.

```json
[
    {
        "id": "pBAWGlZr",
        "description": "r:building:0:room:0:sensor:0",
        "type": "sensor",
        "name": "sensor 0",
        "tag": "lucid_noyce",
        "firmware": "1.1",
        "temperature": 72.68,
        "humidity": 94.86,
        "pressure": 996.32,
        "marker": {
            "status": "running",
            "red": 3.77,
            "blue": 5.05,
            "green": 9.2,
            "location": {
                "lat": 47.60212,
                "long": 122.32719
            }
        }
    },
    {
        "id": "JHkB4UVJ",
        "description": "r:building:0:room:0:sensor:0:occupancy",
        "type": "occupancy",
        "name": "sensor 1",
        "tag": "quirky_taussig",
        "firmware": "1.2",
        "occupancy": 5,
        "lastMeeting": {
            "number": 9,
            "forMinutes": 36
        },
        "corner1": {
            "temperature": 64.97,
            "humidity": 99.14
        },
        "corner2": {
            "temperature": 81.2,
            "humidity": 98.64
        }
    },
    {
        "id": "HeDKfkYw",
        "description": "r:building:0:room:0",
        "type": "room",
        "name": "Entity room 0",
        "tag": "upbeat_engelbart",
        "sensors": [
            {
                "id": "pBAWGlZr"
            },
            {
                "id": "JHkB4UVJ"
            }
        ]
    },
    {
        "id": "83ilcH3W",
        "description": "r:building:0:room:1:sensor:0",
        "type": "sensor",
        "name": "sensor 2",
        "tag": "cocky_johnson",
        "firmware": "0.8",
        "temperature": 69.41,
        "humidity": 73.76,
        "pressure": 904.81,
        "marker": {
            "status": "running",
            "red": 6.02,
            "blue": 3.8,
            "green": 1.7,
            "location": {
                "lat": 47.6152,
                "long": 122.37847
            }
        }
    },
    {
        "id": "zHZgELDp",
        "description": "r:building:0:room:1:sensor:0:occupancy",
        "type": "occupancy",
        "name": "sensor 3",
        "tag": "objective_blackburn",
        "firmware": "1.6",
        "occupancy": 3,
        "lastMeeting": {
            "number": 8,
            "forMinutes": 54
        },
        "corner1": {
            "temperature": 74.7,
            "humidity": 81.6
        },
        "corner2": {
            "temperature": 73.4,
            "humidity": 85.79
        }
    },
    {
        "id": "eTJkox6k",
        "description": "r:building:0:room:1",
        "type": "room",
        "name": "Entity room 1",
        "tag": "serene_beaver",
        "sensors": [
            {
                "id": "83ilcH3W"
            },
            {
                "id": "zHZgELDp"
            }
        ]
    },
    {
        "id": "D00NuDS",
        "description": "r:building:0",
        "type": "building",
        "name": "Entity building 0",
        "tag": "adoring_carson",
        "rooms": [
            {
                "id": "HeDKfkYw"
            },
            {
                "id": "eTJkox6k"
            }
        ]
    },
    {
        "id": "stats",
        "building": 1,
        "room": 2,
        "sensor": 4
    }
]
```

Call the POST method in your store with the above data.
`POST /api/store/<storeid>`

Note that relationships are expressed with nested object. The whole object does not have to be inline, the id is necessary and sufficient to express a relationship. For example the below JSON object expresses relationship between an object with id `eTJkox6k` that has a 'sensors' relationship with two entities with id's `83ilcH3W` and `zHZgELDp`. This expresses two relationships. Those two sensors can be expressed together or separately.

```json
{
        "id": "eTJkox6k",
        "description": "r:building:0:room:1",
        "type": "room",
        "name": "Entity room 1",
        "tag": "serene_beaver",
        "sensors": [
            {
                "id": "83ilcH3W"
            },
            {
                "id": "zHZgELDp"
            }
        ]
    }
```

To query the top level item in the store, the building, use the following query

`GET /api/store/<storeid>/D00NuDS`
This only returns the details associated with the document with id D00NuDS. Notice that the relationships are only pointed to by the id's of the items contained in it.
```json
{
    "id": "D00NuDS",
    "description": "r:building:0",
    "name": "Entity building 0",
    "rooms": [
        {
            "id": "HeDKfkYw"
        },
        {
            "id": "eTJkox6k"
        }
    ],
    "tag": "adoring_carson",
    "type": "building"
}
```

To get the same document but with relationships down to 4 levels, use the following query

`GET /api/store/<storeid>/D00NuDS?level=4`
This will return the top level building along with the floors, rooms, sensor and sensor data along with it.

```json
{
    "id": "D00NuDS",
    "description": "r:building:0",
    "name": "Entity building 0",
    "rooms": [
        {
            "id": "HeDKfkYw",
            "description": "r:building:0:room:0",
            "name": "Entity room 0",
            "sensors": [
                {
                    "id": "JHkB4UVJ",
                    "corner1": {
                        "id": "JHkB4UVJ#corner1",
                        "humidity": 99.14,
                        "temperature": 64.97
                    },
                    "corner2": {
                        "id": "JHkB4UVJ#corner2",
                        "humidity": 98.64,
                        "temperature": 81.2
                    },
                    "description": "r:building:0:room:0:sensor:0:occupancy",
                    "firmware": "1.2",
                    "lastMeeting": {
                        "id": "JHkB4UVJ#lastMeeting",
                        "forMinutes": 36,
                        "number": 9
                    },
                    "name": "sensor 1",
                    "occupancy": 5,
                    "tag": "quirky_taussig",
                    "type": "occupancy"
                },
                {
                    "id": "pBAWGlZr",
                    "description": "r:building:0:room:0:sensor:0",
                    "firmware": "1.1",
                    "humidity": 94.86,
                    "marker": {
                        "id": "pBAWGlZr#marker",
                        "blue": 5.05,
                        "green": 9.2,
                        "location": {
                            "id": "pBAWGlZr#marker#location"
                        },
                        "red": 3.77,
                        "status": "running"
                    },
                    "name": "sensor 0",
                    "pressure": 996.32,
                    "tag": "lucid_noyce",
                    "temperature": 72.68,
                    "type": "sensor"
                }
            ],
            "tag": "upbeat_engelbart",
            "type": "room"
        },
        {
            "id": "eTJkox6k",
            "description": "r:building:0:room:1",
            "name": "Entity room 1",
            "sensors": [
                {
                    "id": "83ilcH3W",
                    "description": "r:building:0:room:1:sensor:0",
                    "firmware": "0.8",
                    "humidity": 73.76,
                    "marker": {
                        "id": "83ilcH3W#marker",
                        "blue": 3.8,
                        "green": 1.7,
                        "location": {
                            "id": "83ilcH3W#marker#location"
                        },
                        "red": 6.02,
                        "status": "running"
                    },
                    "name": "sensor 2",
                    "pressure": 904.81,
                    "tag": "cocky_johnson",
                    "temperature": 69.41,
                    "type": "sensor"
                },
                {
                    "id": "zHZgELDp",
                    "corner1": {
                        "id": "zHZgELDp#corner1",
                        "humidity": 81.6,
                        "temperature": 74.7
                    },
                    "corner2": {
                        "id": "zHZgELDp#corner2",
                        "humidity": 85.79,
                        "temperature": 73.4
                    },
                    "description": "r:building:0:room:1:sensor:0:occupancy",
                    "firmware": "1.6",
                    "lastMeeting": {
                        "id": "zHZgELDp#lastMeeting",
                        "forMinutes": 54,
                        "number": 8
                    },
                    "name": "sensor 3",
                    "occupancy": 3,
                    "tag": "objective_blackburn",
                    "type": "occupancy"
                }
            ],
            "tag": "serene_beaver",
            "type": "room"
        }
    ],
    "tag": "adoring_carson",
    "type": "building"
}
```
