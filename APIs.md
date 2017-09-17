## Description of APIs

## WebSocket

`ws://hostname/EmbASPServerExecutor/home`     

Execute the **program** in "_program_" with the **option** in "_name_" and the specific **solver** in "_language_" and "_engine_"
   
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

### Json Schema
```javascript
{
  "definitions": "API's schema",
  "type": "object",
  "properties": {
    "engine": {
      "default": "dlv",
      "description": "The engine to run the program",
      "type": "string"
    },
    "language": {
      "default": "asp",
      "description": "The language to run the program",
      "type": "string"
    },
    "option": {
          "name": {
            "default": "",
            "description": "The options of the solver",
            "type": "string"
          }
      "type": "array"
    },
    "program": {
        "default": "",
        "description": "The program to be executed",
        "type": "string"
      "type": "array"
    }
  },
 "required": ["engine", "language", "program"]
}
```
### Parameter content type
_application/json_      
### Responses
| Code | Description | Example response |
| ------ | ----- | ----- |
| _success_ | Program executed successfully by the solver using the option specified by the user | `{ "model": "{test(1)}\n", "error": "" }` |
| _failure_ | If there was an error while processing a program | `{ "model": "", "error": "Sorry, there is an error"}` |