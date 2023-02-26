# Navigation
- [Отримати перелік питань по викладачу](#get-v2disciplineTeachersdisciplineTeacherIdquestions)
- [Відправити відповіді в опитуванні про викладача](#post-v2disciplineTeachersdisciplineTeacherIdanswers)
- [Відправити відгук про викладача](#post-v2disciplineTeachersdisciplineTeacherIdresponses)

# Endpoints
### `GET /v2/disciplineTeachers/:disciplineTeacherId/questions`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  params: {
    disciplineTeacherId: string,
  },
  request: {
    user: {
      id: string,
    }
  }
}
```
**Response body**
```ts
{
  teacher: {
    id: string,
    firstName: string,
    middleName: string,
    lastName: string,
    avatar: string,
  },
  subject: {
    id: string,
    name: string,
  },
  categories: {
    name: string,
    count: number,
    questions: {
      id: string,
      name: string,
      criteria: string,
      isRequired: boolean,
      text: string,
      type: 'TOGGLE' | 'TEXT' | 'SCALE',
      description: string,
      display: 'AMOUNT' | 'PERCENT' | 'TEXT',
    }[],
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'disciplineTeacher with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `POST /v2/disciplineTeachers/:disciplineTeacherId/answers`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  params: {
    disciplineTeacherId: string,
  },
  request: {
    user: {
      id: string,
    }
  },
  body: {
    answers: {
      questionId: string,
      value: string,
    }[],
  }
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Question id can not be empty'
400 InvalidBodyException: 'Value can not be empty'

400 InvalidEntityIdException: 'disciplineTeacher with such id is not found'

400 ExcessiveAnswerException: 'There are excessive answers in the request'
400 NotEnoughAnswersException 'There are not enough answers'
400 AlreadyAnsweredException 'This question is already answered'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `POST /v2/disciplineTeachers/:disciplineTeacherId/responses`
**Authorization**
```ts
Bearer <Bot Token>
```
**Request options**
```ts
{  
  params: {
    disciplineTeacherId: string,
  },
  request: {
    user: {
      id: string,
    }
  },
  body: {
    answers: {
      questionId: string,
      value: string,
      userId: string,
    },
  }
}
```
**Response body**
```ts
{
  disciplineTeacherId: string, 
  questionId: string, 
  userId: string, 
  value: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Question id can not be empty'
400 InvalidBodyException: 'Value can not be empty' 
400 InvalidBodyException: 'User id can not be empty'

400 InvalidEntityIdException: 'disciplineTeacher with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```