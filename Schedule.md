# Navigation
* [Парсер розкладу](#post-v2scheduleparse)
* [Отримати постійні заняття групи](#get-v2schedulegroupsgroupIdstatic)
* [Отримати постійні заняття групи для певного тижня](#get-v2schedulegroupsgroupIdstaticfortnight)
* [Отримати тимчасові заняття групи](#get-v2schedulegroupsgroupIdtemporary)
* [Отримати тимчасові заняття групи для певного тижня](#get-v2schedulegroupsgroupIdtemporaryfortnight)
* [Отримати постійне заняття групи](#get-v2schedulelessonsstaticlessonIdfortnight)
* [Отримати тимчасове заняття групи](#get-v2schedulelessonstemporarylessonId)

# Endpoints
### `POST /v2/schedule/parse`
**Authorization**
```ts

```
**Request options**
```ts
{
  query: {
    parser: string,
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
### `GET /v2/schedule/groups/:groupId/static`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  }
}
```
**Response body**
```ts
{
  current: { 
    fortnight: number, 
    week: number, 
    day: number, 
  },
  lessons: {
    id: string,
    startDate: Date,
    endDate: Date,
    type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
    subject: {
      id: string,
      name: string,
    },
    isSelective: boolean,
    isTest: boolean,
  }[]
}
```

**Expected exceptions**
```ts
400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/schedule/groups/:groupId/static/:fortnight`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
    fortnight: number,
  }
}
```
**Response body**
```ts
{
  lessons: {
    id: string,
    startDate: Date,
    endDate: Date,
    type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
    subject: {
      id: string,
      name: string,
    },
    isSelective: boolean,
    isTest: boolean,
  }[]
}
```

**Expected exceptions**
```ts
400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/schedule/groups/:groupId/temporary`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
  }
}
```
**Response body**
```ts
{
  current: { 
    fortnight: number, 
    week: number, 
    day: number, 
  },
  lessons: {
    id: string,
    startDate: Date,
    endDate: Date,
    type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
    subject: {
      id: string,
      name: string,
    },
  }[]
}
```

**Expected exceptions**
```ts
400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/schedule/groups/:groupId/temporary/:fortnight`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    groupId: string,
    fortnight: number,
  }
}
```
**Response body**
```ts
{
  lessons: {
    id: string,
    startDate: Date,
    endDate: Date,
    type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
    subject: {
      id: string,
      name: string,
    },
  }[]
}
```

**Expected exceptions**
```ts
400 InvalidGroupIdException: 'Group with such id is not found'
```

***
### `GET /v2/schedule/lessons/static/:lessonId/:fortnight`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    lessonId: string,
    fortnight: number,
  }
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
  teachers: {
    id: string,
    roles: {
       'LECTURER' | 'LABORANT' | 'PRACTICIAN',
    }[],  
    firstName: string, 
    middleName: string, 
    lastName: string, 
    avatar: string, 
    disciplineTeacherId: string
  }[],
  url: string,
  comment: string,
  homework: string,
  type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
  resources: string,
  evaluatingSystem: string,
  isSelective: boolean,
  startDate: Date,
  endDate: Date,
  isTest: boolean,
}
```

**Expected exceptions**
```ts
```

***
### `GET /v2/schedule/lessons/temporary/:lessonId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    lessonId: string,
  }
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
  teachers: {
    id: string,
    roles: {
       'LECTURER' | 'LABORANT' | 'PRACTICIAN',
    }[],  
    firstName: string, 
    middleName: string, 
    lastName: string, 
    avatar: string, 
    disciplineTeacherId: string
  }[],
  url: string,
  type: 'LECTURE' | 'PRACTICE' | 'LABORATORY' | 'CONSULTATION' | 'WORKOUT' | 'EXAM',
  resources: string,
  evaluatingSystem: string,
  isSelective: boolean,
  startDate: Date,
  endDate: Date,
}
```

**Expected exceptions**
```ts
```