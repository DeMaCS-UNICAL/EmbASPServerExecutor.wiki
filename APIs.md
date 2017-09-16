## Description of APIs

## WebSocket

ws://localhost:8080/EmbASPServerExecutor/**home** -> Executes the program     
### Example value 
```javascript
{
  "language": "asp",
  "engine": "dlv",
  "option": [
    {
      "name": "-silent"
    }
  ],
  "program": [
    "test(1)."
  ]
}
```
### Parameter content type
_application/json_      
### Responses
| Code | Description | Example response |
| ------ | ----- | ----- |
| _success_ | Program executed with its options | `{ "model": "{test(1)}\n", "error": "" }` |