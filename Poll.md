# Navigation
* [Отримати питання ](#get-v2pollquestionsquestionid)
* [Отримати питання за id викладача дисципліни](#get-v2disciplineteachersdisciplineteacheridquestions)
* [Надіслати питання ](#post-v2pollquestions)
* [Видалити питання](#delete-v2pollquestionsquestionid)
* [Оновити питання ](#patch-v2pollquestionsquestionid)
---
* [Додати роль питанню](#post-v2pollquestionsquestionidroles)
* [Видалити роль в питанні](#delete-v2pollquestionsquestionidrolesrole)
---
* [Надіслати відповіді](#post-v2disciplineteachersdisciplineteacheridanswers)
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
  body: {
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
### `POST v2/poll/questions`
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

403 NoPermissionException 'You do not have permission to perform this action'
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

403 NoPermissionException 'You do not have permission to perform this action'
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

403 NoPermissionException 'You do not have permission to perform this action'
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

403 NoPermissionException 'You do not have permission to perform this action'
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

403 NoPermissionException 'You do not have permission to perform this action'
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
    }[],
  }[],
}
```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `POST v2/disciplineTeachers/:disciplineTeacherId/answers`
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

400 ExcessiveAnswerException: 'There are excessive answers in the request'
400 NotEnoughAnswersException 'There are not enough answers'
400 AlreadyAnsweredException 'This question is already answered'

403 NoPermissionException 'You do not have permission to perform this action'
```