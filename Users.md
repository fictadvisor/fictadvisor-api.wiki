# Navigation
- [Верифікувати статус студента](#patch-v2usersuserIdverifyStudent)
- [Верифікувати статус супергероя](#patch-v2usersuserIdverifySuperhero)
- [Запит на оновлення групи](#patch-v2usersuserIdrequestNewGroup)
- [Видалити юзера](#delete-v2usersuserid)
- [Поновити юзера](#patch-v2usersuserid)
- [Отримати усі контакти юзера](#get-v2usersuseridcontacts)
- [Створити контакт](#post-v2usersuseridcontacts)
- [Поновити контакт](#patch-v2usersuseridcontactsname)
- [Видалити контакт](#delete-v2usersuseridcontactsname)
- [Видалити студента](#delete-v2usersuseridstudent)
- [Поновити студента](#patch-v2usersuseridstudent)
- [Отримати юзера для телеграму](#get-v2usersuseridtelegram)
- [Отримати юезра для нього ж самого](#get-v2usersuserid)
# Endpoints

***
### `Patch /v2/users/:userId/verifyStudent`
**Authorization**
```ts

```
**Request options**
```ts

{
  params: {
    state: State;
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
```

***
### `Patch /v2/users/:userId/verifySuperhero`
**Authorization**
```ts

```
**Request options**
```ts

{
  params: {
    state: State;
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
```

***
### `PATCH /v2/users/:userId/requestNewGroup`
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
  body: {
    groupId: string,
    isCaptain: bool,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidParamException: userID
400 InvalidBodyException: 'groupId can not be empty'
400 InvalidBodyException: 'isCaptain can not be empty'
```

***
### `DELETE /v2/users/:userId`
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

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```

***
### `PATCH /v2/users/:userId`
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
  body: {
    username?: string;
    state?: State;
    avatar?: string;
    email?: string;
  },
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidBodyException: username is too short (min: 4)
400 InvalidBodyException: username is too long (max: 30)
400 InvalidBodyException: username can not be empty
400 InvalidBodyException: username contains wrong symbols (only a-z A-Z 0-9)
400 InvalidBodyException: invalid state argument passed
400 InvalidBodyException: avatar link is too long (max: 400)
400 InvalidBodyException: given email ist not email
```

***
### `GET /v2/users/:userId/contacts`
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
  id: string,     
  name: string,
  value: string,
  entityType: entityType, 
  entityId: string,
} 
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```

***
### `POST /v2/users/:userId/contacts`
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
  body: {
    name: string;
    value: string;
  },
}
```
**Response body**
```ts
{
  id: string,     
  name: string,
  value: string,
  entityType: entityType, 
  entityId: string,
} 
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidBodyException: name is too long (max: 20)
400 InvalidBodyException: name can not be empty
400 InvalidBodyException: name contains wrong symbols (a-z A-Z only)
400 InvalidBodyException: value is too long (max: 100)
400 InvalidBodyException: value can not be empty
400 InvalidBodyException: value contains wrong symbols (ACSII only)
```

***
### `PATCH /v2/users/:userId/contacts/:name`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string,
    name: string,
  },
  body: {
    name?: string;
    value?: string;
  },
}
```
**Response body**
```ts
 
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidContactNameException
400 InvalidBodyException: name is too long (max: 20)
400 InvalidBodyException: name contains wrong symbols (a-z A-Z only)
400 InvalidBodyException: value is too long (max: 100)
400 InvalidBodyException: value contains wrong symbols (ACSII only)
```

***
### `DELETE /v2/users/:userId/contacts/:name`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string,
    name: string,
  },
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidContactNameException
```

***
### `DELETE /v2/users/:userId/student`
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

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```

***
### `PATCH /v2/users/:userId/student`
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
  body: {
    firstName?: string;
    lastName?: string;
    middleName?: string;
    groupId?: string;
    state?: State;
  },
}
```
**Response body**
```ts
 
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidBodyException: First name is not correct
400 InvalidBodyException: First name is too short
400 InvalidBodyException: First name is too long
400 InvalidBodyException: Last name is not correct
400 InvalidBodyException: Last name is too short
400 InvalidBodyException: Last name is too long
400 InvalidBodyException: Middle name is not correct
400 InvalidBodyException: Middle name is too short
400 InvalidBodyException: Middle name is too long
400 InvalidBodyException: invalid state argument passed
```

***
### `GET /v2/users/:userId/telegram`
**Authorization**
```ts
Bearer <Telegram Guard>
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
  id: string,          
  email: string,         
  username?: string,          
  avatar?: string,            
  password?: string,        
  telegramId?: int,    
  student: {
    firstName?: string,           
    middleName?: string,           
    lastName?: string,          
    groupId: string,             
    group: Group,               
    selectiveDisciplines: SelectiveDiscipline[]
    roles: UserRole[]
    state: State       
    superhero?: superhero,         
  questionAnswers: QuestionAnswers[]
  lastPasswordChanged: DateTime        
  state: State       
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```

***
### `GET /v2/users/:userId`
**Authorization**
```ts
Bearer <Telegram Guard>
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
  username?: string,      
  email: string,              
  avatar?: string,            
  firstName?: string,           
  middleName?: string,           
  lastName?: string,                   
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```