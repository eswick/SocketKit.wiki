TCPListener listens for incoming connections and returns a `Connection` upon accepting them.

It has one method, `accept()`, which listens for incoming connections and returns a `Connection` object upon accepting a new connection.

## Examples

```swift
var listener: TCPListener

do {
    listener = try TCPListener(port: 80)
} catch var error as TCPListenerError {
    fatalError("Unable to start listener: \(error)")
}

while true {
    do {
        var conn = try listener.accept()
        defer { conn.close() }
        conn.write("Hello, world!")
    } catch {
        print("Error accepting new connection")
        break
    }
}
```