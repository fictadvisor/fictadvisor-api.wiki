# Navigation
- [Отримати перелік всіх викладачів](#get-v2teachers)
- [Отримати всі ролі викладача](#get-v2teachersteacherIdroles)
- [Отримати викладача](#get-v2teachersteacherId)
- [Створити викладача](#post-v2teachers)
- [Оновити викладача](#patch-v2teachersteacherId)
- [Видалити викладача](#delete-v2teachersteacherId)
---
- [Отримати всі контакти викладача](#get-v2teachersteacherIdcontacts)
- [Отримати контакт викладача](#get-v2teachersteacherIdcontactsname)
- [Створити контакт викладача](#post-v2teachersteacherIdcontacts)
- [Оновити контакт викладача](#patch-v2teachersteacherIdcontactsname)
- [Видалити контакт викладача](#delete-v2teachersteacherIdcontactsname)


# Endpoints
### `GET /v2/teachers/`
**Authorization**
```ts
Bearer <JWT AccessToken>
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
  }
}
```
**Response body**
```ts
{
  teachers:{
  id: string,
  firstName: string,
  middleName: string,
  lastName: string,
  description: string,
  avatar: string,
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidQueryException: 'page must be a number'
400 InvalidQueryException: 'pageSize must be a number'
400 InvalidQueryException: 'wrong value for order'
```

***
### `GET /v2/teachers/:teacherId/roles`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
  }
}
```
**Response body**
```ts
{
  roles: string[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: `teacher with such id is not found`
```

***
### `GET /v2/teachers/:teacherId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
  }
}
```
**Response body**
```ts
{
  id: string,
  firstName: string,
  middleName: string,
  lastName: string,
  description: string,
  avatar: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: `teacher with such id is not found`
```

***
### `POST /v2/teachers`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    firstName: string,
    middleName?: string,
    lastName: string,
    description?: string,
    avatar?: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidBodyException: 'firstName is too short (min: 2)'
400 InvalidBodyException: 'firstName is too long (max: 40)'
400 InvalidBodyException: 'firstName can not be empty'

400 InvalidBodyException: 'middleName is too short (min: 2)'
400 InvalidBodyException: 'middleName is too long (max: 40)'

400 InvalidBodyException: 'lastName is too short (min: 2)'
400 InvalidBodyException: 'lastName is too long (max: 40)'
400 InvalidBodyException: 'lastName can not be empty'

400 InvalidBodyException: 'description is too long (max: 400)'
```

***
### `PATCH /v2/teachers/:teacherId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  }

  body: {
    firstName?: string,
    middleName?: string,
    lastName?: string,
    description?: string,
    avatar?: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityException: 'teacher with such id is not found'

400 InvalidBodyException: 'firstName is too short (min: 2)'
400 InvalidBodyException: 'firstName is too long (max: 40)'

400 InvalidBodyException: 'middleName is too short (min: 2)'
400 InvalidBodyException: 'middleName is too long (max: 40)'

400 InvalidBodyException: 'lastName is too short (min: 2)'
400 InvalidBodyException: 'lastName is too long (max: 40)'

400 InvalidBodyException: 'description is too long (max: 400)'
```

***
### `DELETE /v2/teachers/:teacherId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/contacts`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
  }
}
```
**Response body**
```ts
{
  contacts:{
    name: string,
    value: string,
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: `teacher with such id is not found`
```

***
### `GET /v2/teachers/:teacherId/contacts/:name`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
    name: string,
  }
}
```
**Response body**
```ts
{
  name: string,
  value: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

400 InvalidContactNameException: `сontact with such name is not found`
```

***
### `POST /v2/teachers/:teacherId/contacts/`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
  }

  body:{
    name: string,
    value: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

400 InvalidBodyException: 'name is too long (max: 20)'
400 InvalidBodyException: 'name can not be empty'

400 InvalidBodyException: 'value is too long (max: 100)'
400 InvalidBodyException: 'value can not be empty'
```

***
### `PATCH /v2/teachers/:teacherId/contacts/:name`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
    name: string,
  }

  body:{
    name?: string,
    value?: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
400 InvalidContactNameException: `сontact with such name is not found`

400 InvalidBodyException: 'name is too long (max: 20)'

400 InvalidBodyException: 'value is too long (max: 100)'
```

***
### `DELETE /v2/teachers/:teacherId/contacts/:name`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params:{
    teacherId: string,
    name: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
400 InvalidContactNameException: `сontact with such name is not found`
```