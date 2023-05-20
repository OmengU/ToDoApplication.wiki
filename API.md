**Note:** The following merely contains the documentation of the API. A detailed description about the implementation can be found in the [backend](https://github.com/OmengU/ToDoApplication/wiki/Backend) section.

**Note:** The following documentation consists of Markdown which has been generated from a swagger yaml file. Swagger is enabled by default in Asp.net web API applications. The conversion was performed using the following tool: https://github.com/syroegkin/swagger-markdown. The output was further modified to include example values for body/response of endpoints.
# ToDoAPI
## Version: 1.0

### /api/ToDo

#### GET (Get All)
##### Parameters

**no parameters**


##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:18:11.927Z"
}
```

#### POST
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body |  | Yes | [ToDoDto](#ToDoDto) |

Example Body:
```json
{
  "title": "string",
  "content": "string"
}
```

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:30:40.337Z"
```

### /api/ToDo/{id}

#### DELETE
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:32:01.860Z"
}
```

#### GET (Get by ID)
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:33:43.003Z"
}
```

#### PATCH (Change Title/Content)
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string (uuid) |
| body | body | new data | Yes | [ToDoDto](#ToDoDto) |

Example Body:
```json
{
  "title": "string",
  "content": "string"
}
```

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:35:37.739Z"
}
```

### /api/ToDo/{id}/complete

#### PATCH (Set Complete)
##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ToDo](#ToDo) |

Example Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "content": "string",
  "isCompleted": true,
  "creationDate": "2023-05-19T09:36:56.391Z"
}
```

### Models


#### ToDo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| content | string |  | No |
| creationDate | dateTime | used for sorting | No |
| id | string (uuid) | Primary Key | No |
| isCompleted | boolean |  | No |
| title | string |  | No |

#### ToDoDto

| Name | Type | Required |
| ---- | ---- | ----------- |
| content | string | Yes |
| title | string | Yes |