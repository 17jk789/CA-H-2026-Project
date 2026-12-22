# Plotterish Communication Protocol

<!-- TOC -->
* [Plotterish Communication Protocol](#plotterish-communication-protocol)
    * [Connection Lifecycle](#connection-lifecycle)
        * [Connection Establishment](#connection-establishment)
        * [Data Transission](#data-transission)
        * [Keep Connection Alive](#keep-connection-alive)
        * [Close Connection](#close-connection)
        * [System calls](#system-calls)
* [Error Messages](#error-messages)
<!-- TOC -->

## Connection Lifecycle

### Connection Establishment

1.1. Serial Connection
    Open the serial port.

```cpp
serial.setPortName("COM3");
serial.setBaudRate(115200);
serial.open(IQODevice::ReadWrite);
```

1.2. Hello (Desktop -> Arduino)
    Desktop singlaize the Arduino that he wants to crate an connection.

```json
{
  "type": "hello",
  "device": "Desktop"
}
```

1.3. Welcome (Aduino -> Desktop)
    The Arduino checks the protokollversion and apllays.

```json
{
  "type": "welcome",
  "device": "Arduino"
}
```

1.4. Session Initialization (Desktop -> Arduino, Arduino -> Desktop)

```json
{
  "type": "session_init",
  "session_id": 1234
}
```

```json
{
  "type": "session_ready",
  "session_id": 1234
}
```

1.5. Ready (Aduino -> Desktop)

```json
{
  "type": "ready",
  "session_id": 1234
}
```

### Data Transission

2.1. Send G-Code (Desktop -> Arduino)
    
```json
{
  "type": "gcode",
  "id": 1234,
  "job_id": 1,
  "line": "GLG28 X100 Y100",
  "charakters": 13
}
```

2.2 Replay (Arduino -> Desktop):

```json
{
  "type": "ack",
  "job_id": 1,
  "id": 1234
}
```

or

```json
{
  "type": "error",
  "id": 1234,
  "job_id": 1,
  "message": "G-Code syntax is invalid"
}
```

2.3 After Run (Arduino -> Desktop)

```json
{
  "type": "done",
  "job_id": 1,
  "id": 1234
}
```

or

```json
{
  "type": "error",
  "id": 1234,
  "job_id": 1,
  "message": "G-Code syntax is invalid"
}
```

### Keep Connection Alive

All 30 sek:

3.1 Desktop -> Arduino

```json
{
  "type": "ping",
  "id": 1234
}
```

3.2 Arduino -> Desktop

```json
{
  "type": "pong",
  "id": 1234
}
```

### Close Connection

4.1 Desktop -> Arduino

```json
{
  "type": "finish",
  "id": 1234
}
```

### System calls

5.1 Stop

```json
{
  "type": "stop",
  "id": 1234
}
```

5.2 Position

Desktop -> Arduino

```json
{
  "type": "pos",
  "id": 1234
}
```

Arduino -> Desktop

```json
{
  "type": "position",
  "id": 1234,
  "x", 100.0,
  "y", 50.0,
  "z": 0.0,
}
```


5.3 Default Position

```json
{
  "type": "def_pos",
  "id": 1234
}
```

# Error Messages

- "G-Code syntax is invalid"
- "A motor or Arduino error occurred"