### Authentication

Reading all events are available for anonymous users without a token. Unsafe operations on events require the `officer` or `admin` role.

### Parameters

| Name | Type | Description
| --- | --- | --- |
| `filter` | `string` | Indicates which sort of events to return. |

### List events

List all events:

```
GET /events
```

### Create an event

```
POST /events
```


