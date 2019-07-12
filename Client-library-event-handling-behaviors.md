# Client library Event handling behaviors
This page describes the behavior of the WebSocket client library when some events occur.

## Creation of the WebSocket proxy
1. Creation of the WebSocket (or any compatible API, like SockJS).
2. Wrapping the WebSocket inside the ES6 Proxy.
   1. Configuration of the message converter (for binary messages)
   2. Configuration of the protocol adapter (RAW, STOMP, etc)
   3. The WebSocket Proxy overrides the callbacks to allow message interception.
3. WebSocket connection is established (or not).

## When the connection status changes
1. The WebSocket Proxy picks up the status change via the overriden callback.
2. The WebSocket Proxy prepares the appropriate action to alter the state.
3. The WebSocket Proxy dispatches the action to the Content Page.
4. The WebSocket Proxy invokes the original callback with the original parameters.

## When a message is received
1. The WebSocket receives a message. Appropriate callback is invoked.
2. The WebSocket Proxy picks up the message
3. The message converter converts the message from binary to text (if required)
4. The protocol adapter interprets the message and dispatches the right action to alter the state.
   - Channel joined confirmation
   - Protocol connection established
5. The WebSocket Proxy dispatches the action to the Content Page.
6. The WebSocket Proxy invokes the original callback (with the original message) so the application is notified of the message.

## When a message is sent
1. The WebSocket Proxy is invoked with the message instead of the WebSocket.
2. The message converter converts the message from binary to text (if required)
3. The protocol adapter interprets the message and dispatches the right action to alter the state
   - Joining a channel
   - Sending a message to a channel
   - Establishing custom protocol connection
4. The WebSocket Proxy dispatches the action to the Content Page.
5. The WebSocket Proxy forwards the original message to the WebSocket.
