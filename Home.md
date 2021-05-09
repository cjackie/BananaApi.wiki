# Banana API - API Between Game Server and Clients

Status: Draft

## Objective

This doc describes the API provided by Game server for the purpose of game development. The aim is creating a lightweight API for handling communication between game servers and clients. The protocol provides a minimal set of APIs for higher layers to implement Game logic.

## Details

## Message format

The message content is an array of bytes. The first byte is EventType which determines the format. The subsequent bytes are made up of elements such as uint8, int32, and char. element[N] represents an array of N elements with the same type, for example int32[8] means an array of 32bit integers with size 8. When an element is not defined in the message format in the API section, such as SessionID, see Appendix for its definition. Each message is at most 2^16-1 bytes (~65KB).

## Network Connection

Prior to the use of The API, clients must establish a reliable and secure connection between the client and server, for example TCP + TLS, and WSS (Secure Websocket). The underlying network protocol depends on the platform where the game is targeting.

## API

### **Connect to Game Server**

This must be the first call that clients made before using other APIs. Upon connection success, a Session is created. Session ends with Ping from the client timeout.

Client → Server

| ConnectServer: EventType |
| --- |
| MagicNumber: uint32 |
| AuthType: char |
| Username: char[256] |
| Password: char[256] |

MagicNumber is always 0x1589CB79. AuthType is &#39;A&#39;.

If SessionID already persists for Username, then error code is returned back to the client.

Server → Client

| ConnectServer: EventType |
| --- |
| SessionID |
| UserID |
| ErrorCode |

Upon error, SessionID is empty, and ErrorCode describes the error. Otherwise, SessionID is returned. SessionID is stored on the client for subsequent API calls. See Appendix for more details on SessionID. UserID is an unique ID understood by the server for the user.

### **Room**

A User is in at most 1 room. Room has a life cycle which starts with CreateRoom and ends with LeaveRoom for the last User in Room.

#### Create a room

Client → server

| CreateRoom: EventType |
| --- |
| SessionID |

Server creates a RoomCode (uint32). Code is 1:1 mapping. RoomCode is recycled for use once all users have left the room.

Server → Client

| CreateRoom: EventType |
| --- |
| RoomCode: uint32 |

RoomCode identifies the room created.

#### **Join a room**

Client → Server

| JoinRoom: EventType |
| --- |
| SessionID |
| RoomCode: uint32 |

RoomCode is one that returned from CreateRoom.

Server → Client

| JoinRoom: EventType |
| --- |
| ErrorCode |

#### **Leave a room**

Client → Server

| LeaveRoom: EventType |
| --- |
| SessionID |

Server → Client

| LeaveRoom: EventType |
| --- |
| ErrorCode |

#### Sample Rooms

Clients initiate a subscription for N number of rooms. The rooms returned are at most N, which is a subset of all rooms available for joining. Server sends back all rooms at first. Subsequently, The server may send a list of rooms removed multiple times for N rooms, until rooms are all removed, or client sends a SampleRooms again. In the latter case, the server sends back M rooms and repeats the process.

Client → Server

| SampleRooms: EventType |
| --- |
| SessionID |
| NumberOfRooms: uint16 |

NumberOfRooms can be 0.

Server (1+)→ Client

| SampleRooms: EventType |
| --- |
| NumberOfRooms: uint16 |
| FirstTurn: bool |
| RoomCodes: uint32[NumberOfRooms] |

FirstTurn is true when the response is the first response from the request, which means RoomCodes is an array of Rooms available for joining, otherwise RoomCodes is an array of Rooms that are no longer available for joining.

### **Broadcast in a room**

#### **Server broadcast**

Server → Clients in a room

| ServerBroadcast: EventType |
| --- |
| ActionID: uint16 |
| NumberOfBytes: uint32 |
| Payload: byte[NumberOfBytes] |

#### **Client broadcast**

Client -\&gt; Server

| ClientBroadcast: EventType |
| --- |
| SessionID |
| ActionID: uint16 |
| NumberOfBytes: uint32 |
| Payload: byte[NumberOfBytes] |

Server -\&gt; Client

Server simply forwards the Payload to all clients in the Room.

| ClientBroadcast: EventType |
| --- |
| ActionID: uint16 |
| NumberOfBytes: uint32 |
| Payload: byte[NumberOfBytes] |

### **Storage**

Storage saves data that persists with the life cycle of an object indicated by the StorageType. Storage content is a set of key value pairs where key is an array of char and the value is bytes. Each key is unique per StorageType. There are following StorageType:

- SessionStorage persists until the Connection drops.
- RoomStorage persists until Room is destroyed.
- UserStorage is the storage of Users. When User is temporary (deleted after Session ended), the storage ends with User gets deleted. Otherwise, it persists permanently.

#### **UpdateStorage**

Client -\&gt; Server

| UpdateStorage: EventType |
| --- |
| SessionID |
| StorageType |
| KeySize: uint16 |
| Key: char[KeySize] |
| ValueSize: uint32 |
| ValueSize: byte[ValueSize] |

Server -\&gt; Client

| UpdateStorage: EventType |
| --- |
| ErrorCode |

#### **GetStorage**

Client -\&gt; Server

| GetStorage: EventType |
| --- |
| SessionID |
| StorageType: Byte |
| KeySize: uint16 |
| Key: char[KeySize] |

Server -\&gt; Client

| GetStorage: EventType |
| --- |
| ValueSize: uint32 |
| ValueSize: byte[ValueSize] |

## Ping

Ping tells Server that the client still exists

Client -\&gt; Server

| Ping: EventType |
| --- |
| SessionID |

The client sends a Ping at least every 5 seconds to maintain the session with the server. If a server has not received a Ping from the client for 5 seconds, the client is considered lost.

Server -\&gt; Client

| Ping: EventType |
| --- |

If the client has not received a Ping from the server for 5 seconds, the server is considered lost.

## Appendix

## UserID

| uint64 |
| --- |

Any bytes below or equal to 0x00 00 00 00 00 00 00 FF are reserved.

## SessionID

| UserID: uint64 |
| --- |
| SecretCode: byte[16] |

SecretCode is 128 bits.

## StorageType

| byte |
| --- |

Any bytes below or equal to 0x0F are reserved. Built-in storage types

- 0x01 SessionStorage
- 0x02 RoomStorage
- 0x03 UserStorage

## ErrorCode

| uint8 |
| --- |

ErrorCode is 0 when the API is successful, otherwise non-zero.

## Built-in EventType

| uint16 |
| --- |

- CreateRoom: 0x0001
- JoinRoom: 0x0002
- ServerBroadcast: 0x0003
- ClientBroadcast: 0x0004
- ConnectServer: 0x0005
- LeaveRoom: 0x0006
- SampleRooms: 0x0007
- Ping: 0x0008
- UpdateStorage: 0x0009
- GetStorage: 0x000A