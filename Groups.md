# Navigation
* [Створити групу](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#post-apiv2groups)
* [Оновити групу](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#patch-apiv2groupsgroupid)
* [Видалити групу](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#delete-apiv2groupsgroupid)
* [Отримати групу](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groupsgroupid)
* [Отримати відсортовані групи](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groups)
* [Отримати студентів групи](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groupsgroupidstudents)
* [Отримати старосту групи](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groupsgroupidcaptain)
* [Отримати дисципліни групи](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groupsgroupiddisciplines)
* [Отримати дисципліни з вчителями групи](https://github.com/fictadvisor/fictadvisor-api/wiki/_new?wiki%5Bname%5D=_Footer#get-apiv2groupsgroupiddisciplinesteachers)
* [Додати пошти нових користувачів до групи]()
* [Підтвердити належність студента до групи]()
* [Надати чи забрати роль модератора групи]()
* [Видалити студента з групи]()
# Endpoints
### `POST /api/v2/groups`
Authorisation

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
```

***

### `PATCH /api/v2/groups/:groupId`

Authorisation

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
```
***
### `DELETE /api/v2/groups/:groupId`
Authorisation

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
```
***
### `GET /api/v2/groups/:groupId` 
Authorisation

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
```
***
### `GET /api/v2/groups`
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
```
***
### `GET /api/v2/groups/:groupId/students`
***
### `GET /api/v2/groups/:groupId/captain`
***
### `GET /api/v2/groups/:groupId/disciplines`
***
### `GET /api/v2/groups/:groupId/disciplinesTeachers`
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