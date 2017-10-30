`var dateSocket = new WebSocket("ws://localhost:8080/websocket-date");`

`dateSocket.onopen = function(event) {`
   `console.log("Open: ");`
   `console.log(event);`
`}`

`dateSocket.onmessage = function(event) {`
   `console.log("Message: ");`
   `console.log(event);`
`}`

`dateSocket.onerror = function(event) {`
   `console.log("Error: ");`
   `console.log(event);`
`}`

`dateSocket.onclose = function(event) {`
   `console.log("Close: ");`
   `console.log(event);`
`}`

`function sendCurrentTime() {`
   `dateSocket.send(new Date());`
`}`

`function closeSocket() {`
   `dateSocket.close();`
`}`

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
   `<meta charset="UTF-8">`
   `<title>WebSocket Client</title>`

   `<script src="client.js"></script>`
`</head>`
`<body>`
   `<h1>WebSocket Client</h1>`
   `<button onclick="sendCurrentTime()">Send current time</button>`
   `<button onclick="closeSocket()">Close socket</button>`
`</body>`
`</html>`

