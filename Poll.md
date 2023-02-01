# Endpoints


### `GET /v2/questions/:questionId`
**Authorization**
```ts

```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts
{
  question: {
    id: string,
    category: string,
    name: string,
    description: string,
    text: string,
    isRequired: boolean,
    criteria: string,
    type: QuestionType,
  }  
}
```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `POST v2/questions`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `DELETE v2/questions/:questionId`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `PATCH v2/questions/:questionId`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `POST v2/questions/:questionId/roles`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

*** 
### `DELETE /questions/:questionId/roles/:role`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
    role: TeacherRole,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
400 InvalidEntityIdException: 'questionRole with such id is not found'
```