## Dialogues

Method | Path                 | Return Model  | Summary
-------|----------------------|---------------|--------
GET    | /dialogues           | Dialogue[]    | Lists active dialogues
DELETE | /dialogues/{id}      | void          | Disconnects an active dialogue from the proxy

### GET /dialogues
Gets a list of the active dialogues registered on the proxy

### DELETE /dialogues/{id}
Deletes an active dialogue on the proxy and removes the control channels. 
