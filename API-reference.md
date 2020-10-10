## File server

### Client side

Client should sends its requests to the 7000 port of the FS.

#### Download chunk
```
GET /chunks/<chunkID>
```

*Query parameters:* `token`

*Required:* FS expect READ request for that chunkID and token.

*Effect:* The response body will contain the binary data of the chunk.

#### Upload chunk
```
POST /chunks/<chunkID>
```

*Query parameters:* `token`

*Required:* FS should expect WRITE request for that chunkID and token. The chunk should not exists on the FS.

*Effects:* FS will store the chunk with the data from the request's body. It will send `receivedChunk` confirmation to NS.

### Server side

#### Expect action
```
POST /expect/write
POST /expect/read
```

*Query parameters:* `token`

*Required:* Request body should contain a plain JSON array of strings -- chunkIDs for which to expect action.

*Effects:* FS starts to expect specified action for token and the listed chunks. If for some chunks an action was already expected, it is replaced.

#### Cancel token
```
POST /cancelToken
```

*Query parameters:* `token`

*Effects:* All expected actions associated are removed. For WRITE expectations, if some chunks were completed, they will be removed from DB.

## Name Server

### Client side

A lot of methods....

### Server side

#### Confirm chunk receive
```
POST /confirm/receivedChunk
```

*Query parameters:* `chunkID`

*Effects:* NS server is notified that the chunk with the ID was received by the sender FS.