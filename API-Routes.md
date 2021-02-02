#### Backend Routes

##### Users API

| HTTP Verb | Route                     | Function                             |
| :-------- | :------------------------ | :----------------------------------- |
| GET       | `/api/users/`             | user authentication                  |
| POST      | `/api/users/login`        | user log in                          |
| GET       | `/api/users/logout`       | user log out                         |
| POST      | `/api/users/signup`       | user signup / log in                 |
| GET       | `/api/users/unauthorized` | Returns unauthorized when auth fails |

##### Clients API

| HTTP Verb | Route                      | Function                                  |
| :-------- | :------------------------- | :---------------------------------------- |
| GET       | `/api/clients`   | Get all clients for an authenticated user |
| GET       | `/api/clients/<client_id>` | Get a specific client                     |
| POST      | `/api/clients`            | Create a client                           |
| PUT       | `/api/clients/<client_id>` | Edit a client's information               |
| DELETE    | `/api/clients/<client_id>` | Delete a specific client                  |

##### Repair API

| HTTP Verb | Route                     | Function                                        |
| :-------- | :------------------------ | :---------------------------------------------- |
| GET       | `/api/repairs`   | Get all repair events for an authenticated user |
| GET       | `/api/repairs/<client_id>` | Get all repair events for a specific client     |
| POST      | `/api/repairs/`            | Create a repair event                           |
| PUT       | `/api/repairs/<repair_id>` | Edit a repair event's information               |
| DELETE    | `/api/repairs/<repair_id>` | Delete a specific repair event                  |

##### Task API

| HTTP Verb | Route                   | Function                            |
| :-------- | :---------------------- | :---------------------------------- |
| POST      | `/api/task/<repair_id>` | Create a task for a repair          |
| PUT       | `/api/task/<task_id>`   | Edit a task's information           |
| DELETE    | `/api/task/<task_id>`   | Delete a specific task              |
