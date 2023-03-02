# Navigation
- [Верифікувати статус студента](#patch-v2usersuseridverifyStudent)
- [Верифікувати статус супергероя](#patch-v2usersuseridverifySuperhero)
- [Запит на оновлення групи](#patch-v2usersuseridrequestNewGroup)
- [Додати супергероя](#post-v2usersuseridsuperhero)
- [Надати користувачу роль](#post-v2usersuseridroles)
- [Забрати у користувача роль](#delete-v2usersuseridrolesroleId)
- [Видалити юзера](#delete-v2usersuserid)
- [Поновити юзера](#patch-v2usersuserid)
- [Отримати усі контакти юзера](#get-v2usersuseridcontacts)
- [Створити контакт](#post-v2usersuseridcontacts)
- [Поновити контакт](#patch-v2usersuseridcontactsname)
- [Видалити контакт](#delete-v2usersuseridcontactsname)
- [Видалити студента](#delete-v2usersuseridstudent)
- [Поновити студента](#patch-v2usersuseridstudent)
- [Отримати юзера для телеграму](#get-v2usersuseridtelegram)
- [Приєднання телеграму до зареєстрованого акаунту](#post-v2usersuseridtelegram)
- [Отримати юезра для нього ж самого](#get-v2usersuserid)
- [Під'єднати Telegram](#post-v2usersuseridtelegram-1)

# Endpoints

***
### `Patch /v2/users/:userId/verifyStudent`
**Authorization**
```ts
Bearer <Bot Token>
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
  body: {
    state: 'APPROVED' | 'PENDING' | 'DECLINED', 
    isCaptain: boolean,
  },
}
```
**Response body**
```ts
{
  firstName: string,
  middleName: string,
  lastName: string,
  user: {
    id: string,
    username: string,
    email: string,
    telegramId: number,
    avatar: string,
    state: 'APPROVED' | 'PENDING' | 'DECLINED',
  },
  group: string,
  roles: {
    role: 'CAPTAIN' | 'MODERATOR' | 'STUDENT',
  },
  state: 'APPROVED' | 'PENDING' | 'DECLINED',
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'State is not an enum'
400 InvalidBodyException: 'isCaptain must be a boolean'
```

***
### `Patch /v2/users/:userId/verifySuperhero`
**Authorization**
```ts
Bearer <Bot Token>
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
  body: {
    state: 'APPROVED' | 'PENDING' | 'DECLINED',
  },
}
```
**Response body**
```ts
{
  userId: string, 
  dorm: boolean
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'State is not an enum'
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
    isCaptain: boolean,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Group id can not be empty'
400 InvalidBodyException: 'IsCaptain is not a number'
400 InvalidBodyException: 'IsCaptain can not be empty'
```

***
### `POST /v2/users/:userId/superhero`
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
    dorm: boolean,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Dorm is not a number'
```

***
### `Post /v2/users/:userId/roles`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
  body: {
    roleId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Role id can not be empty'
```

***
### `DELETE /v2/users/:userId/roles/:roleId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    userId: string,
    roleId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'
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
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'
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
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Username is too short (min: 2)'
400 InvalidBodyException: 'Username is too long (max: 40)'
400 InvalidBodyException: 'Username is not correct (a-zA-Z0-9_)'
400 InvalidBodyException: 'State is not an enum'
400 InvalidBodyException: 'Avatar link is too long (max: 400)'
400 InvalidBodyException: 'Email is not an email'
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
  contacts: {
    id: string,
    link: string,  
    name: string, 
    displayName: string
  }[],
} 
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'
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
    name: string,
    value: string,
  },
}
```
**Response body**
```ts
{
  id: string,     
  name: string,
  value: string,
} 
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Name is too long (max: 100)'
400 InvalidBodyException: 'Name can not be empty'
400 InvalidBodyException: 'Name is not correct (a-zA-Z0-9A-Я(укр.)\\-\' )'
400 InvalidBodyException: 'Display name is too long (max: 100)'
400 InvalidBodyException: 'Display name can not be empty'
400 InvalidBodyException: 'Display name contains wrong symbols (ASCII only)'
400 InvalidBodyException: 'Link is too long (max: 200)'
400 InvalidBodyException: 'Link can not be empty'
400 InvalidBodyException: 'Link contains wrong symbols (ASCII only)'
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
{
  id: string, 
  link: string, 
  name: string, 
  displayName: string,
}
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidContactNameException: 'Contact with such name is not found'

400 InvalidBodyException: 'Display name is too long (max: 100)'
400 InvalidBodyException: 'Display name contains wrong symbols (ASCII only)'
400 InvalidBodyException: 'Link is too long (max: 200)'
400 InvalidBodyException: 'Link contains wrong symbols (ASCII only)'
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
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidContactNameException: 'Contact with such name is not found'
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
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'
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
    firstName?: string,
    lastName?: string,
    middleName?: string,
    groupId?: string,
    state?: 'APPROVED' | 'PENDING' | 'DECLINED',
  },
}
```
**Response body**
```ts
{
  firstName: string,
  middleName: string,
  lastName: string,
  user: {
    id: string,
    username: string,
    email: string,
    telegramId: number,
    avatar: string,
    state: 'APPROVED' | 'PENDING' | 'DECLINED',
  },
  group: string,
  roles: {
    role: 'CAPTAIN' | 'MODERATOR' | 'STUDENT',
  },
  state: 'APPROVED' | 'PENDING' | 'DECLINED',
}
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'First name is not correct (A-Я(укр.)\\-\' )'
400 InvalidBodyException: 'First name is too short (min 2)'
400 InvalidBodyException: 'First name is too long (max 40)'

400 InvalidBodyException: 'Last name is not correct (A-Я(укр.)\\-\' )'
400 InvalidBodyException: 'Last name is too short (min 2)'
400 InvalidBodyException: 'Last name is too long (max 40)'

400 InvalidBodyException: 'Middle name is not correct (A-Я(укр.)\\-\' )'
400 InvalidBodyException: 'Middle name is too short (min 2)'
400 InvalidBodyException: 'Middle name is too long (max 40)'

400 InvalidBodyException: 'State is not an enum'
```

***
### `GET /v2/users/:userId/telegram`
**Authorization**
```ts
Bearer <Bot Token>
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
  telegramId: number,         
  username: string, 
  email: string, 
  firstName: string, 
  lastName: string, 
  middleName: string, 
  avatar: string,  
  group: {
    id: string, 
    code: string
  },
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'user with such id is not found'
```

***
### `POST /v2/users/:userId/telegram`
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
    auth_date: number,
    first_name: string,
    hash: string,
    id: number,
    last_name: string,
    photo_url: string,
    username: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'first_name can not be empty'
400 InvalidBodyException: 'hash can not be empty'
400 InvalidBodyException: 'photo_url can not be empty'
400 InvalidBodyException: 'username can not be empty'
```

***
### `GET /v2/users/:userId`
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
  telegramId: number,         
  username: string, 
  email: string, 
  firstName: string, 
  lastName: string, 
  middleName: string, 
  avatar: string,  
  group: {
    id: string, 
    code: string
  },                   
}
```
**Expected exceptions**
```ts
403 NoPermissionException 'You do not have permission to perform this action'

400 InvalidEntityIdException: 'user with such id is not found'
```

***
### `POST /v2/users/:userId/telegram`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    auth_date: number,
    first_name: string,
    hash: string,
    id: number,
    last_name?: string,
    photo_url: number,
    username: number,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidTelegramCredentialsException 'Your telegram hash is invalid'
```