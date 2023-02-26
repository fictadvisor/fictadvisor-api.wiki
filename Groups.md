# Navigation
* [Створити групу](#post-v2groups)
* [Отримати відсортовані групи](#get-v2groups)
* [Отримати групу](#get-v2groupsgroupid)
* [Оновити групу](#patch-v2groupsgroupid)
* [Видалити групу](#delete-v2groupsgroupid)
* [Отримати студентів групи](#get-v2groupsgroupidstudents)
* [Отримати старосту групи](#get-v2groupsgroupidcaptain)
* [Отримати дисципліни з вчителями групи](#get-v2groupsgroupiddisciplinesteachers)
* [Отримати дисципліни групи](#get-v2groupsgroupiddisciplines)
* [Додати пошти нових користувачів до групи](#post-v2groupsgroupidaddemails)
* [Підтвердити належність студента до групи](#patch-v2groupsgroupidverifyuserId)
* [Надати чи забрати роль модератора групи](#patch-v2groupsgroupidswitchuserId)
* [Видалити студента з групи](#delete-v2groupsgroupidremoveuserId)
* [Отримати неперевірених студентів старостою](#get-v2groupsgroupidunverifiedstudents)

# Endpoints
### `POST /v2/groups`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    code: string,
  },
}
```
**Response body**
```ts
{
  id: string, 
  code: string,
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You need permission for this'

400 InvalidBodyException: 'Proper name is expected' 
400 InvalidBodyException: 'Code can not be empty'
```

***
### `GET /v2/groups`
**Authorization**
```ts
```
**Request options**
```ts
{  
  query: {
    page?: number,
    pageSize?: number,
    search?: string,
    sort?: string,
    order?: 'asc' | 'desc',
  },
}
```
**Response body**
```ts
{
  groups: {
    id: string,
    code: string,
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidQueryException: 'page must be a number'
400 InvalidQueryException: 'pageSize must be a number'
400 InvalidQueryException: 'wrong value for order'
```

***
### `GET /v2/groups/:groupId` 
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  code: string,
}
```
**Expected exceptions**
```ts
400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `PATCH /v2/groups/:groupId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
``` ts
{
  params: {
    groupId: string,
  },
  body: {
    code: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  code: string,
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidBodyException: 'Proper name is expected' 
400 InvalidBodyException: 'Code can not be empty'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `DELETE /v2/groups/:groupId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/groups/:groupId/students`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
  students: {
    id: string, 
    telegramId: number, 
    username: string,
    group: {
      id: string, 
      code: string
      role: "STUDENT" | "CAPTAIN" | "MODERATOR",
    },
    firstName: string,
    middleName: string,
    lastName: string,
    email: string,
    avatar: string,
  }[],
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/groups/:groupId/captain`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
  id: string, 
  state: 'APPROVED' | 'PENDING' | 'DECLINED', 
  username: string, 
  email: string, 
  telegramId: number, 
  avatar: string,
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/groups/:groupId/disciplinesTeachers`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
  id: string, 
  subject: {
    id: string,
    name: string,
  },
  year: number, 
  semester: number, 
  isSelective: boolean, 
  teachers: {
    id: string,
    disciplineTeacherId: string,
    roles: ('LECTURER' | 'LABORANT' | 'PRACTICIAN')[],
    firstName: string,
    middleName: string,
    lastName: string,
    description: string,
    avatar: string,
  }[],
}[]
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/groups/:groupId/disciplines`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
  disciplines: {
    id: string, 
    subject: {
      id: string,
      name: string,
    }, 
    year: number, 
    semester: number, 
    isSelective: boolean,
  }[],
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `POST /v2/groups/:groupId/addEmails`
Authorisation
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
  body: {
    emails: string[],
  },
}
```
**Response body**
```ts
{
  users: {
    id: srting,
    email: string,
  }[],
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'

400 InvalidBodyException: 'Email can not be empty' 
400 InvalidBodyException: 'One of emails is not an email'
```

***
### `PATCH /v2/groups/:groupId/verify/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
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
    code: string,
    role: "STUDENT" | "CAPTAIN" | "MODERATOR",
  },
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'State is not an enum'
```

***
### `PATCH /v2/groups/:groupId/switch/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
    userId: string,
  },
  body: {
    roleName: 'STUDENT' | 'MODERATOR',
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
400 InvalidEntityIdException: 'user with such id is not found'

400 InvalidBodyException: 'Role name can not be empty'
```

***
### `DELETE /v2/groups/:groupId/remove/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
    userId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
400 InvalidEntityIdException: 'user with such id is not found'
```

***
### `GET /v2/groups/:groupId/unverifiedStudents`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
{
 
  students: {
    id: string, 
    telegramId: number,
    username: string, 
    email: string, 
    firstName: string,
    middleName: string,
    lastName: string,  
    avatar: string,  
    group: {
      id: string, 
      code: string,
    },
  }[],
}
```
**Expected exceptions**
```ts
403 NoPermissionException: 'You do not have permission to perform this action'

400 InvalidGroupIdException: 'Group with such id is not found'
```