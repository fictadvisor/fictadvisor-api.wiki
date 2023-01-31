# Navigation
* [Створити групу](#post-apiv2groups)
* [Оновити групу](#patch-apiv2groupsgroupid)
* [Видалити групу](#delete-apiv2groupsgroupid)
* [Отримати групу](#get-apiv2groupsgroupid)
* [Отримати відсортовані групи](#get-apiv2groups)
* [Отримати студентів групи](#get-apiv2groupsgroupidstudents)
* [Отримати старосту групи](#get-apiv2groupsgroupidcaptain)
* [Отримати дисципліни групи](#get-apiv2groupsgroupiddisciplines)
* [Отримати дисципліни з вчителями групи](#get-apiv2groupsgroupiddisciplinesteachers)
* [Додати пошти нових користувачів до групи](#post-apiv2groupsgroupidaddemails)
* [Підтвердити належність студента до групи](#patch-apiv2groupsgroupidverifyuserId)
* [Надати чи забрати роль модератора групи](#patch-apiv2groupsgroupidswitchuserId)
* [Видалити студента з групи](#delete-apiv2groupsgroupidremoveuserId)
# Endpoints
### `POST /api/v2/groups`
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
403 NoPermissionExeption: You need permission for this
400 InvalidBodyException: Proper name is expected
```

***

### `PATCH /api/v2/groups/:groupId`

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
403 NoPermissionExeption: You need permission for this
400 InvalidBodyException: Proper name is expected
400 InvalidParamsExeption: groupId
```
***
### `DELETE /api/v2/groups/:groupId`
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
403 NoPermissionExeption: You need permission for this
400 InvalidParamsExeption: groupId
```
***
### `GET /api/v2/groups/:groupId` 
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
400 InvalidParamsExeption: groupId
```
***
### `GET /api/v2/groups`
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
### `GET /api/v2/groups/:groupId/students`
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
  }[]
}
```

Expected expections

```typescript
403 NoPermissionExeption: You need permission for this
400 InvalidParamsExeption: groupId
```
***
### `GET /api/v2/groups/:groupId/captain`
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
  }
}
```

Expected expections

```typescript
403 NoPermissionExeption: You need permission for this
400 InvalidParamsExeption: groupId
```
***
### `GET /api/v2/groups/:groupId/disciplines`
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
403 NoPermissionExeption: You need permission for this
400 InvalidParamsExeption: groupId
```
***
### `GET /api/v2/groups/:groupId/disciplinesTeachers`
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
    teahers:{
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
403 NoPermissionExeption: You need permission for this
400 InvalidParamsExeption: groupId
```
***
### `POST /api/v2/groups/:groupId/addEmails`
Authorisation

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
emails: string[]
}
```

Response body

```typescript
{
users: {[
  id: srting,
  email: string,
  ]}
}
```

Expected expections

```typescript
403 NoPermissonExeption
```
***
### `PATCH /api/v2/groups/:groupId/verify/:userId`
Authorisation

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
state: State
}
```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonExeption
```
***
### `PATCH /api/v2/groups/:groupId/switch/:userId`
Authorisation

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript
{
roleName: RoleName
}
```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonExeption
```
***
### `DELETE /api/v2/groups/:groupId/remove/:userId`
Authorisation

```typescript
Bearer <JWT AccessToken>
```

Request options

```typescript

```

Response body

```typescript

```

Expected expections

```typescript
403 NoPermissonExeption
```