# Navigation
- [Отримати предмет за id](#get-v2subjectssubjectid)
- [Отримати перелік всіх предметів](#get-v2subjects)
- [Створити предмет](#post-v2subjects)
- [Оновити предмет](#patch-v2subjectssubjectId)
- [Видалити предмет](#delete-v2subjectssubjectId)

# Endpoints
### `GET /v2/subjects/:subjectId`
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
{
  id: string,
  name: string,
}
```
**Expected exceptions**
```ts
400 InvalidParamException: 'subjectId'
```

***
### `GET /v2/subjects`
**Authorization**
```ts
Bearer <JWT AccessToken>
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
  subjects: {
    name: string,
    id: string,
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
  params:{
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