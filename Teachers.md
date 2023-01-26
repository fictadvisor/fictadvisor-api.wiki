# Navigation
- [Отримати перелік всіх викладачів](#get-v2teachers)
- [Отримати викладача](#get-v2teachersteacherId)
- [Створити викладача](#post-v2teachers)
- [Оновити викладача](#patch-v2teachersteacherId)
- [Видалити викладача](#delete-v2teachersteacherId)

- [Отримати контакт викладача](#delete-vsubjectssubjectId)
- [Отримати всі контакти викладача](#delete-v2subjectssubjectId)
- [Створити контакт викладача](#delete-v2subjectssubjectId)
- [Оновити контакт викладача](#delete-v2subjectssubjectId)
- [Видалити контакт викладача](#delete-v2subjectssubjectId)


# Endpoints
### `GET /v2/teachers/`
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
### `GET /v2/teachers/:teacherId`
**Authorization**
```ts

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
    middleName: string,
    lastName: string,
    description: string,
    avatar: string,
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