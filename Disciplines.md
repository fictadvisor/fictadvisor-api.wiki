# Navigation
- [Створити дисципліну](#post-v2disciplines)

# Endpoints
***
### `POST /v2/disciplines`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    groupId: string,
    subjectId: string,
    semester: number,
    year: number,
    isSelective?: boolean,
    evaluatingSystem?: string,
    resource?: string,
  },
}
```
**Response body**
```ts
{
  id: string,
  groupId: string,
  subjectId: string,
  semester: number,
  year: number,
  isSelective?: boolean,
  evaluatingSystem?: string,
  resource?: string,
}
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Group id can not be empty'
400 InvalidBodyException: 'Subject id can not be empty'

403 NoPermissionException 'You do not have permission to perform this action'
```