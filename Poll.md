# Navigation
* [Отримати питання ](#get-v2questionsquestionid)
* [Отримати питання за id викладача дисципліни](#get-v2disciplineteacheridquestions)
* [Надіслати питання ](#post-v2questions)
* [Видалити питання](#delete-v2questionsquestionid)
* [Оновити питання ](#patch-v2questionsquestionid)
---
* [Додати роль питанню](#post-v2questionsquestionidroles)
* [Видалити роль в питанні](#delete-v2questionsquestionidrolesrole)
---
* [Надіслати відповіді](#post-v2disciplineteacheridanswers)
# Endpoints


### `GET /v2/poll/questions/:questionId`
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
    type: 'TEXT' | 'SCALE' | 'TOGGLE',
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
   body: {
     category: string,
     type: TEXT | SCALE | TOGGLE,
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
### `DELETE v2/poll/questions/:questionId`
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
### `PATCH v2/poll/questions/:questionId`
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
     type?: TEXT | SCALE | TOGGLE,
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
### `POST v2/poll/questions/:questionId/roles`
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
    role: 'LECTURER' | 'LABORANT' | 'PRACTICIAN',  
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
### `DELETE v2/poll/questions/:questionId/roles/:role`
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
### `GET v2/disciplineTeachers/:disciplineTeacherId/questions`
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
### POST `v2/disciplineTeachers/:disciplineTeacherId/answers`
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
    user: {
      id: string,
      email: string,
      username?: string,
      avatar?: string,
      password?: string,
      telegramId?: number,
      lastPasswordChanged: string,
      state: 'APPROVED' | 'PENDING' | 'DECLINED',
    }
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