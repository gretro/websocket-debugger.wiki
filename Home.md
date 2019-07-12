# WebSocket Debugger

The goal of this project is to provide tooling to help debug Websocket communication. Today, on the market, a few tools are available, but they don't make it available to debug the actual traffic inside one's application. The goal is to provide a Chrome / Firefox extension able to analyze WebSocket traffic in a way that makes it easier for developers to work with the technology.

## Components
 - Client library, injected by the extension in the web page (just like Redux DevTools)
   - Uses ES6 Proxy to catch and copy WebSocket traffic
   - Understands and deciphers the WebSocket traffic (allows for custom protocols to be understood and allows for binary data to be translated in an understandable form). 
 - Content Page
   - Injects client library
   - Proxies messages to the background page.
 - Background Page (Event page)
   - Keeps the state of all active tabs
   - Streams state changes to active DevTools panels
 - DevTools Panel
   - Allows the user to interact with the WebSocket instances

## Flow of messages
1. Client establishes a connection with a WebSocket.