# Navigation
- [Отримати предмет за id](#get-v2subjectssubjectid)
- [Отримати перелік всіх предметів](#get-v2subjects)
- [Створити предмет](#post-v2subjects)
- [Оновити предмет](#patch-v2subjectssubjectId)
- [Видалити предмет](#delete-v2subjectssubjectId)

# Endpoints
***
### `GET /v2/subjects/:subjectId`
**Scenario**
>
**Authorization**
```ts
Bearer <JWT Token>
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
  name: string
}
```
**Expected exceptions**
```ts
400 InvalidParamException: subjectId
```

***
### `GET /v2/subjects`
**Scenario**
>
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts

```
**Response body**
```ts
{
  subjects: [{
  name: string
  id: string
  }]
}
```
**Expected exceptions**
```ts

```

***
### `POST /v2/subjects`
**Scenario**
>
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  name: string,
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts

```

***
### `PATCH /api/v2/subjects/:subjectId`
**Scenario**
>
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  name: string,
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts

```

***
### `DELETE /api/v2/subjects/:subjectId`
**Scenario**
>
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts

```
**Response body**
```ts

```
**Expected exceptions**
```ts

```