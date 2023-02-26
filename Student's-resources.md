# Navigation
- [Отримати перелік всіх ресурсів](#get-v2studentResources)
- [Отримати ресурс за id](#get-v2studentResourcesresourceId)
- [Створити ресурс](#post-v2studentResources)
- [Оновити ресурс](#patch-v2studentResourcesresourceId)
- [Видалити ресурс](#delete-v2studentResourcesresourceId)

# Endpoints
### `GET /v2/studentResources`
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
  studentResources: {
    id: string, 
    link: string, 
    name: string, 
    icon: string,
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
### `GET /v2/studentResources/:resourceId`
**Authorization**
```ts
```
**Request options**
```ts
{  
  params: {
    resourceId: string
  },
}
```
**Response body**
```ts
{
  id: string, 
  link: string, 
  name: string, 
  icon: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'resource with such id is not found'
```

***
### `POST /v2/studentResources`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  body: {
    name: string, 
    link: string, 
    icon: string,
  },
}
```
**Response body**
```ts
{
  id: string, 
  name: string, 
  link: string, 
  icon: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Name is too short (min: 3)'
400 InvalidBodyException: 'Name is too long (max: 50)'
400 InvalidBodyException: 'Name can not be empty'

400 InvalidBodyException: 'Link can not be empty'

400 InvalidBodyException:'Icon can not be empty'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `PATCH /v2/studentResources/:resourceId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  params: {
    resourceId: string,
  },
  body: {
    name: string, 
    link?: string, 
    icon?: string,
  },
}
```
**Response body**
```ts
{
  id: string, 
  name: string, 
  link: string, 
  icon: string,
}
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'resource with such id is not found'

400 InvalidBodyException: 'Name is too short (min: 3)'
400 InvalidBodyException: 'Name is too long (max: 50)'

403 NoPermissionException 'You do not have permission to perform this action'
```

***
### `DELETE /v2/studentResources/:resourceId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{  
  params: {
    resourceId: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidEntityIdException: 'resource with such id is not found'

403 NoPermissionException 'You do not have permission to perform this action'
```