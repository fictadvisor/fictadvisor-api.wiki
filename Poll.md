# Navigation
* [Отримати питання ](#get-v2questionsquestionid)
* [Надіслати питання ](#post-v2questions)
* [Видалити питання](#delete-v2questionsquestionid)
* [Оновити питання ](#patch-v2questionsquestionid)
* [Присвоїти роль питанню](#post-v2questionsquestionidroles)
* [Видалити роль в питання](#delete-v2questionsquestionidrolesrole)
* [Отримати питання за id викладача дисципліни](#get-v2disciplineteacheridquestions)
* [Надіслати відповіді](#post-v2disciplineteacheridanswers)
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
  body: {
     category: string,
     type: QuestionType,
     name: string,
     text: string,
     criteria?: string,
     description?: string,
     isRequired?: boolean,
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
  body:{
     text?: string,
     name?: string,
     criteria?: string,
     type?: QuestionType,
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
  body:{
    role: TeacherRole,  
    isShown: boolean,
    isRequired: boolean,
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
    disciplineTeacherId: string,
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
  request: {
    
  }
  body: {
    answers: {
      questionId: string; 
      value: string;
    }[]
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