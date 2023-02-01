# Navigation
* [Створити групу](#post-v2groups)
* [Оновити групу](#patch-v2groupsgroupid)
* [Видалити групу](#delete-v2groupsgroupid)
* [Отримати групу](#get-v2groupsgroupid)
* [Отримати відсортовані групи](#get-v2groups)
* [Отримати студентів групи](#get-v2groupsgroupidstudents)
* [Отримати старосту групи](#get-v2groupsgroupidcaptain)
* [Отримати дисципліни групи](#get-v2groupsgroupiddisciplines)
* [Отримати дисципліни з вчителями групи](#get-v2groupsgroupiddisciplinesteachers)
* [Отримати неперевірених студентів старостою](#get-v2groupsgroupidunverifiedstudents)
* [Додати пошти нових користувачів до групи](#post-v2groupsgroupidaddemails)
* [Підтвердити належність студента до групи](#patch-v2groupsgroupidverifyuserId)
* [Надати чи забрати роль модератора групи](#patch-v2groupsgroupidswitchuserId)
* [Видалити студента з групи](#delete-v2groupsgroupidremoveuserId)
# Endpoints
### `POST /v2/groups`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  body: {
    code: string,
  }
}
```

Response body

```typescript
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidBodyException: Proper name is expected
```

***

### `PATCH /v2/groups/:groupId`

Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

``` typescript
{
  params: {
    groupId: string,
  },
  body: {
    code: string,
  }
}
```

Response body

```typescript
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidBodyException: Proper name is expected
400 InvalidParamsException: groupId
```
***
### `DELETE /v2/groups/:groupId`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups/:groupId` 
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  id: string,
  code: string,
}
```

Expected expections

```typescript
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{  
  query: {
    page?: number,
    pageSize?: number,
    search?: string,
    sort?: string,
    order?: 'asc' | 'desc',
  }
}
```

Response body

```typescript
{
  groups: {
    id: string,
    code: string,
  }[]
}
```

Expected expections

```typescript
400 InvalidQueryException: page must be a number
400 InvalidQueryException: pageSize must be a number
400 InvalidQueryException: wrong order value
```
***
### `GET /v2/groups/:groupId/students`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  students: {
    firstName: string,
    middleName: string,
    lastName: string,
    email: string,
    avatar: string,
    role: string,
    id: string,
  }[]
}
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups/:groupId/captain`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  captain: {
    firstName: string,
    middleName: string,
    lastName: string,
    email: string,
    username: string,
    avatar: string,
    id: string,
  }
}
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups/:groupId/disciplines`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  disciplines: {
    id: string,
    subjectName: string,
  }[]
}
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups/:groupId/disciplinesTeachers`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  disciplines: {
    id: string,
    subjectName: string,
    teachers: {
      id: string,
      firstName: string,
      middleName: string,
      lastName: string,
      description: string,
      avatar: string,
    }[]
  }[]
}
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `GET /v2/groups/:groupId/unverifiedStudents`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  }
}
```

Response body

```typescript
{
  students: {
    firstName: string,
    middleName: string,
    lastName: string,
    email: string,
    avatar: string,
    id: string,
  }[] 
}
```

Expected expections

```typescript
403 NoPermissionException: You need permission for this
400 InvalidParamsException: groupId
```
***
### `POST /v2/groups/:groupId/addEmails`
Authorisation

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
  },
  body: {
    emails: string[]
  },
}
```

Response body

```typescript
{
  users: {
    id: srting,
    email: string,
  }[]
}
```

Expected expections

```typescript
403 NoPermissonException
400 InvalidParamsException: groupId
```
***
### `PATCH /v2/groups/:groupId/verify/:userId`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
    userId: string,
  },
  body: {
    state: State
  },
}
```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonException
400 InvalidParamsException: groupId
400 InvalidEntityIdException: userId
```
***
### `PATCH /v2/groups/:groupId/switch/:userId`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
    userId: string,
  },
  body: {
    roleName: RoleName
  },
}
```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonException
400 InvalidParamsException: groupId
400 InvalidEntityIdException: userId
```
***
### `DELETE /v2/groups/:groupId/remove/:userId`
Authorization

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
  params: {
    groupId: string,
    userId: string,
  },
}

```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonException
400 InvalidParamsException: groupId
400 InvalidEntityIdException: userId
```