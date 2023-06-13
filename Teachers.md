# Navigation
- [Отримати перелік всіх викладачів](#get-v2teachers)
- [Отримати всі ролі викладача](#get-v2teachersteacherIdroles)
- [Отримати всі пердмети викладача](#get-v2teachersteacherIdsubjects)
- [Отримати викладача на предметі](#get-v2teachersteacherIdsubjectssubjectId)
- [Отримати оцінки викладача](#get-v2teachersteacherIdmarks)
- [Отримати коментарі про викладача](#get-v2teachersteacherIdcomments)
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
### `GET /v2/teachers`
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
    group?: string,
  },
}
```
**Response body**
```ts
{
  teachers: {
    id: string,
    firstName: string,
    middleName: string,
    lastName: string,
    description: string,
    avatar: string,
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
### `GET /v2/teachers/:teacherId/roles`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
}
```
**Response body**
```ts
{
  roles: ( 'LECTURER' | 'LABORANT' | 'PRACTICIAN' )[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/subjects`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
}
```
**Response body**
```ts
{
  subjects: {
    id: string,
    name: string,
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/marks`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
  query: {
    subjectId?: string,
    year?: number,
    semester?: number,
  },
}
```
**Response body**

if `type` is 'RADAR' or 'CIRCLE'
```ts
{
  marks: {
    name: string,
    amount: number,
    type: 'RADAR' | 'CIRCLE',
    mark: number,
  }[]
}
```
if `type` is 'AMOUNT'
```ts
{
  marks: {
    name: string,
    amount: number,
    type: 'AMOUNT',
    mark: {
      1: number,
      2: number,
      ...
      10: number,
    },
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/comments`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
  query: {
    subjectId?: string,
    year?: number,
    semester?: number,
  },
}
```
**Response body**
```ts
{
  questions: {
    name: string,
    amount: number,
    comments: {
      discipline: string,
      semester: number,
      year: 2023,
      comment: string,
    }[],
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/subjects/:subjectId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
    subjectId: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  firstName: string,
  middleName: string,
  lastName: string,
  avatar: string,
  subject: {
    id: string,
    name: string,
  },
  roles: ('PRACTICIAN' | 'LABORANT' | 'LECTURER')[],
  contacts: {
    id: string,
    name: string,
    displayName: string,
    link: string,
  }[]
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
400 InvalidEntityIdException: 'subject with such id is not found'
```

***
### `GET /v2/teachers/:teacherId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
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
    description: string,
    avatar: string,
  },
  roles: ( 'LECTURER' | 'LABORANT' | 'PRACTICIAN' )[],
  contacts: {
    link: string, 
    id: string, 
    name: string, 
    displayName: string,
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
```

***
### `GET /v2/teachers/:teacherId/disciplines`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
  query: {
    notAnswered: boolean,
  },
}
```
**Response body**
```ts
{
  disciplineTeacherId: string,
  subjectName: string,
}[]
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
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
{
  id: strng,
  firstName: string,
  middleName?: string,
  lastName: string,
  description?: string,
  avatar?: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'FirstName is too short (min: 2)'
400 InvalidBodyException: 'FirstName is too long (max: 40)'
400 InvalidBodyException: 'FirstName can not be empty'
400 InvalidBodyException: 'First name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'MiddleName is too short (min: 2)'
400 InvalidBodyException: 'MiddleName is too long (max: 40)'
400 InvalidBodyException: 'Middle name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'LastName is too short (min: 2)'
400 InvalidBodyException: 'LastName is too long (max: 40)'
400 InvalidBodyException: 'LastName can not be empty'
400 InvalidBodyException: 'Last name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'description is too long (max: 400)'

403 NoPermissionException 'You do not have permission to perform this action'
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
  },
  body: {
    firstName?: string,
    middleName?: string,
    lastName?: string,
    description?: string,
    avatar?: string,
  },
}
```
**Response body**
```ts
{
  id: strng,
  firstName: string,
  middleName?: string,
  lastName: string,
  description?: string,
  avatar?: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

400 InvalidBodyException: 'FirstName is too short (min: 2)'
400 InvalidBodyException: 'FirstName is too long (max: 40)'
400 InvalidBodyException: 'First name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'MiddleName is too short (min: 2)'
400 InvalidBodyException: 'MiddleName is too long (max: 40)'
400 InvalidBodyException: 'Middle name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'LastName is too short (min: 2)'
400 InvalidBodyException: 'LastName is too long (max: 40)'
400 InvalidBodyException: 'Last name is incorrect (A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'description is too long (max: 400)'

403 NoPermissionException 'You do not have permission to perform this action'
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
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `GET /v2/teachers/:teacherId/contacts`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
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
    displayName: string,
  }[],
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `GET /v2/teachers/:teacherId/contacts/:name`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    teacherId: string,
    name: string,
  },
}
```
**Response body**
```ts
{
  name: string, 
  displayName: string, 
  link: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
400 InvalidContactNameException: `сontact with such name is not found`
```

***
### `POST /v2/teachers/:teacherId/contacts`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    teacherId: string,
  },
  body: {
    name: string,
    displayName: string,
    link: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  name: string, 
  displayName: string, 
  link: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

400 InvalidBodyException: 'Name is too long (max: 100)'
400 InvalidBodyException: 'Name me can not be empty'
400 InvalidBodyException: 'Name is not correct (a-zA-Z0-9A-Я(укр.)\\-\' )'

400 InvalidBodyException: 'Display name is too long (max: 100)'
400 InvalidBodyException: 'Display name can not be empty'
400 InvalidBodyException: 'Display name contains wrong symbols (ASCII only)'

400 InvalidBodyException: 'Link is too long (max: 200)'
400 InvalidBodyException: 'Link can not be empty'
400 InvalidBodyException: 'Link contains wrong symbols (ASCII only)'

403 NoPermissionException 'You do not have permission to perform this action'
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
  params: {
    teacherId: string,
    name: string,
  },
  body: {
    displayName?: string,
    link?: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'
400 InvalidContactNameException: `сontact with such name is not found`

400 InvalidBodyException: 'Display name is too long (max: 100)'
400 InvalidBodyException: 'Display name contains wrong symbols (ASCII only)'

400 InvalidBodyException: 'Link is too long (max: 200)'
400 InvalidBodyException: 'Link contains wrong symbols (ASCII only)'

403 NoPermissionException 'You do not have permission to perform this action'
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
  params: {
    teacherId: string,
    name: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'teacher with such id is not found'

400 InvalidContactNameException: `сontact with such name is not found`

403 NoPermissionException 'You do not have permission to perform this action'
```