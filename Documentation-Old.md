The documentation consists of a list of endpoints implemented in this API. For each endpoint, the method, path, request and response object, and authorization required to interact with the endpoint are described. Endpoints are divided into categories. The name of the category indicates which entity or group of entities is processed

- [Subjects](#subjects)
- [Teachers](#teachers)
- [Disciplines](#disciplines)
- [Groups](#groups)
- [Users](#users)
- [Auth](#auth)
- [Security](#security)
- [Poll](#poll)
- [Schedule](#schedule)

# Subjects

### `GET /v2/subjects/:subjectId`
***
**Authorization**
```ts
Bearer <JWT Token>
```
**Request options**
```ts
{
  params: {
    subjectId: string,
  }
}
```
**Response body**
```ts
{
  id: string,
  name: string
}
```
**Expected exceptions**
```ts
400 InvalidParamException: subjectId
```

# Teachers



# Disciplines



# Groups



# Users



# Auth



# Security



# Poll




# Schedule