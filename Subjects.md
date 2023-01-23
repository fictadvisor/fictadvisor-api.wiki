# Navigation
- [Отримати предмет за id](#Отримати предмет за id)
- [Отримати перелік всіх предметів](#/api/v2/subjects)


***
### Отримати предмет за id `GET /v2/subjects/:subjectId`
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
### `GET /api/v2/subjects`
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