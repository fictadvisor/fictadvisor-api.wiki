# Navigation
* [Отримати питання ](#get-v2pollquestionsquestionid)
* [Отримати вчителів на яких ще не була дана відповідь](#get-v2pollteachersuserId)
* [Надіслати питання ](#post-v2pollquestions)
* [Видалити питання](#delete-v2pollquestionsquestionid)
* [Оновити питання ](#patch-v2pollquestionsquestionid)
---
* [Додати роль питанню](#post-v2pollquestionsquestionidroles)
* [Видалити роль в питанні](#delete-v2pollquestionsquestionidrolesrole)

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
  },
}
```
**Response body**
```ts
{
  id: string,
  category: string,
  name: string,
  description: string,
  text: string,
  isRequired: boolean,
  criteria: string,
  type: 'TEXT' | 'SCALE' | 'TOGGLE',
  display: 'AMOUNT' | 'PERCENT' | 'TEXT',
}
```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'question with such id is not found'
```

***
### `GET /v2/poll/teachers/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
}
```
**Response body**
```ts
{
  teachers: {
    disciplineTeacherId: string,
    roles: ( 'LECTURER' | 'LABORANT' | 'PRACTICIAN' )[],
    firstName: string,
    middleName: string,
    lastName: string,
    avatar: string,
    subject: {
      id: string,
      name: string,
    },
  }[],
}
```

**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `POST v2/poll/questions`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    category: string;
    type: TEXT | SCALE | TOGGLE;
    name: string;
    text: string;
    criteria?: string;
    description?: string;
    isRequired?: boolean;
    roles: {
      role: 'LECTURER' | 'LABORANT' | 'PRACTICIAN',
      isShown: boolean,
      isRequired: boolean,
    }[],
  },
}
```
**Response body**
```ts
{
  id: string, 
  category: string, 
  name: string, 
  description?: string, 
  text: string, 
  isRequired: boolean, 
  criteria?: string, 
  type: 'TOGGLE' | 'TEXT' | 'SCALE', 
  display: 'AMOUNT' | 'PERCENT' |' TEXT',
  questionRoles: {
    role: 'LECTURER' | 'LABORANT' | 'PRACTICIAN',
    isShown: boolean,
    isRequired: boolean,
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Role can not be empty'

400 InvalidBodyException: 'Visibility parameter is not a boolean'
400 InvalidBodyException: 'Visibility parameter can not be empty'

400 InvalidBodyException: 'Requirement parameter is not a boolean'
400 InvalidBodyException: 'Requirement parameter can not be empty'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `DELETE v2/poll/questions/:questionId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  },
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
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  },
  body:{
    text?: string,
    name?: string,
    criteria?: string,
    type?: 'TEXT' | 'SCALE' | 'TOGGLE',
    display?: 'AMOUNT' | 'PERCENT' |' TEXT',
  },
}
```
**Response body**
```ts
{
  id: string, 
  category: string, 
  name: string, 
  description: string, 
  text: string, 
  criteria: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Type is not an enum'

400 InvalidEntityIdException: 'question with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `POST v2/poll/questions/:questionId/roles`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
  },
  body:{
    role: 'LECTURER' | 'LABORANT' | 'PRACTICIAN',  
    isShown: boolean,
    isRequired: boolean,
  },
}
```
**Response body**
```ts
{
  questionId: string,
  role: 'LECTURER' | 'LABORANT' | 'PRACTICIAN',
  isShown: boolean,
  isRequired: boolean,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Role can not be empty'

400 InvalidBodyException: 'Visibility parameter is not a boolean'
400 InvalidBodyException: 'Visibility parameter can not be empty'

400 InvalidBodyException: 'Requirement parameter is not a boolean'
400 InvalidBodyException: 'Requirement parameter can not be empty'

400 InvalidEntityIdException: 'question with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

*** 
### `DELETE v2/poll/questions/:questionId/roles/:role`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    questionId: string,
    role: TeacherRole,
  },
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