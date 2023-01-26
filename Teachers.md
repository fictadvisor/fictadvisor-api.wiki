# Navigation
- [Отримати викладача](#get-v2subjectssubjectid)
- [Отримати перелік всіх викладачів](#get-v2subjects)
- [Створити викладача](#post-v2subjects)
- [Оновити викладача](#patch-v2subjectssubjectId)
- [Видалити викладача](#delete-v2subjectssubjectId)

- [Отримати контакт викладача](#delete-vsubjectssubjectId)
- [Отримати всі контакти викладача](#delete-v2subjectssubjectId)
- [Створити контакт викладача](#delete-v2subjectssubjectId)
- [Оновити контакт викладача](#delete-v2subjectssubjectId)
- [Видалити контакт викладача](#delete-v2subjectssubjectId)


# Endpoints
### `GET /v2/teachers/`
**Authorization**
```ts

```
**Request options**
```ts

```
**Response body**
```ts
{
  id: string,
  firstName: string,
  middleName: string,
  lastName: string,
}
```
**Expected exceptions**
```ts
400 InvalidQueryException: 'page must be a number'
400 InvalidQueryException: 'pageSize must be a number'
400 InvalidQueryException: 'wrong value for order'
```

***
### `GET /v2/subjects`
**Authorization**
```ts

```
**Request options**
```ts
{
  query: {
    page?: number,
    pageSize?: number,
    search?: string,
    sort?: string,
    order?: 'asc' | 'desc',
  }
}
```
**Response body**
```ts
{
  subjects: {
    name: string,
    id: string,
  }[]
}
```
**Expected exceptions**
```ts

```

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
  }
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
400 InvalidBodyException: 'name is too short (min: 5)'
400 InvalidBodyException: 'name is too long (max: 150)'
400 InvalidBodyException: 'name can not be empty'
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
  }
  body: {
    name: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidParamException: 'subjectId'
400 InvalidBodyException: 'name is too short (min: 5)'
400 InvalidBodyException: 'name is too long (max: 150)'
400 InvalidBodyException: 'name can not be empty'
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
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidParamException: subjectId
```