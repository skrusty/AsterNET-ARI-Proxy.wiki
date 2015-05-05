## Dialogues

Method | Path                   | Return Model  | Summary
-------|------------------------|---------------|--------
GET    | v1/dialogues           | Dialogue[]    | Lists active dialogues
DELETE | v1/dialogues/{id}      | void          | Disconnects an active dialogue from the proxy

### GET v1/dialogues
Gets a list of the active dialogues registered on the proxy

### DELETE v1/dialogues/{id}
Deletes an active dialogue on the proxy and removes the control channels. 

## Dialogue Models
### Dialogue
Property    | Type     | Summary
------------|----------|---------------|--------
Id          | string   | The dialogue ID (UUID/Guid format)
Application | string   | The associated stasis application 
Created     | datetime | The datetime the dialogue was created
MsgCount    | int      | The number of messages processed for this dialogue ??