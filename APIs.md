## Description of APIs

## WebSocket

The ASPServerExecutor waits until the  _LoIDE_ Node web Server opens a communication canal to send the data.

When the ASPServerExecutor opens the connection, send to the web Server the text _“Running”_ to indicate that it will process the data and that the connection has been successful.

It processes the data with DLV or CLingo solver, based on the request, and sends them to the web server who is waiting for a response.

The data, goes up again until the Gui that will show them on the right container.