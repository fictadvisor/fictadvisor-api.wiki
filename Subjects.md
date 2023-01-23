# Navigation
- [Отримати предмет за id](### `GET /v2/subjects/:subjectId`)


### `GET /v2/subjects/:subjectId`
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
**Scenario**
>
***
### `GET /v2/subjects/:subjectId`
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