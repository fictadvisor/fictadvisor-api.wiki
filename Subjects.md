# Navigation
- [Створити предмет](#post-v2subjects)
- [Оновити предмет](#patch-v2subjectssubjectId)
- [Видалити предмет](#delete-v2subjectssubjectId)

# Endpoints
***
### `POST /v2/subjects`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    name: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  name: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Name is too short (min: 5)'
400 InvalidBodyException: 'Name is too long (max: 150)'
400 InvalidBodyException: 'Name can not be empty'
400 InvalidBodyException: 'Name is incorrect (a-zA-Z0-9A-Я(укр.)\-\' )(/+.,")'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `PATCH /v2/subjects/:subjectId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    subjectId: string,
  },
  body: {
    name: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  name: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Name is too short (min: 5)'
400 InvalidBodyException: 'Name is too long (max: 150)'
400 InvalidBodyException: 'Name can not be empty'
400 InvalidBodyException: 'Name is incorrect (a-zA-Z0-9A-Я(укр.)\\-\' )(/+.,")'

400 InvalidEntityIdException: 'subject with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `DELETE /v2/subjects/:subjectId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    subjectId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'subject with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```