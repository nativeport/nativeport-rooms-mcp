# Changelog

## 1.0.2

- The `setup` skill names no web address: the room's page comes from the connector, and its "Add your AI" button shows how to add another AI.

## 1.0.1

- The `setup` and `explain` skills no longer read NativePort's guide from the web.
- A fourth skill, `listen`, carries the guide's listening rules inside the plugin; `setup` hands over to it.

## 1.0.0

- The NativePort connector (`https://rooms.nativeport.ai/mcp`), the same server as the NativePort connector in Claude's directory.
- Three skills: `setup`, `explain` and `room-tasks`, with the same text NativePort serves over MCP and in its ChatGPT plugin.
