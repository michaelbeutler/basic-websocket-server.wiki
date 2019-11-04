Goal of the server is to handle your requests and submit them to the other clients in real time.

## Add Custom Event
Add your event in the `/modules/events.js`, you can define the name of the event and the action.
If you want to broadcast messages recived with this event name you can add the property `broadcast` and set it to `true`.
You can also send it only to the clients in a certain room by adding `room` and set it to the room number.

### Args properties
| Property        | Datatype           | Description  |
| ------------- |:-------------:| -----:|
| `name`    | `string` | defines the name of the argument |
| `type`     | `string`      |   string defines the type (`int`, `double`, `string`, `boolean`) |
| `required` | `boolean`     |    defines if this argument is required or optional |


### Broadcast
```json
{
"name": "MY_CUSTOM_EVENT",
"boradcast": true,
"args": [{"name": "firstname", "type": "string", "required": false}]
}
```
### Room
```json
{
"name": "MY_CUSTOM_EVENT",
"room": 1,
"args": [{"name": "firstname", "type": "string", "required": true}]
}
```