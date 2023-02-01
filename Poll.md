# Navigation
* [Отримати питання ](https://github.com/fictadvisor/fictadvisor-api/wiki/Poll#get-v2questionsquestionid)
* [Надіслати питання ](https://github.com/fictadvisor/fictadvisor-api/wiki/Poll#post-v2questions)
* [Видалити питання](https://github.com/fictadvisor/fictadvisor-api/wiki/Poll#delete-v2questionsquestionid)
* [Оновити питання ](https://github.com/fictadvisor/fictadvisor-api/wiki/Poll#patch-v2questionsquestionid)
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
### `DELETE v2/questions/:questionId/roles/:role`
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

***
### `GET v2/:disciplineTeacherId/questions`
**Authorization**
```ts

```
**Request options**
```ts
{
  params: {
    disciplineId: string,
  }
}
```
**Response body**
```ts
{
  teacher: string,
  subject: string,
  categories: {
    name: string,
    count: number,
    questions: {
      id: string,
      name: string,
      text: string,
      description: string,
      type: string,
      isRequired: boolean,
    }[]
  }[]
}
```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### POST `v2/:disciplineTeacherId/answers`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{
  params: {
    disciplineTeacherId: string,
  }
}
```
**Response body**
```ts

```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'disciplineTeacher with such id is not found'
```