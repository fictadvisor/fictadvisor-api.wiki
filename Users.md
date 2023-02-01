# Navigation
- [Верифікувати статус студента](#patch-v2usersuserIdverifyStudent)
- [Верифікувати статус супергероя](#patch-v2usersuserIdverifySuperhero)
- [Видалити юзера](#)
- [Поновити юзера](#)
- [Отримати усі контакти юзера](#)
- [Створити контакт](#)
- [Поновити контакт](#)
- [Видалити контакт](#)
- [Видалити студента](#)
- [Поновити студента](#)
- [Отримати юзера для телеграму](#)
- [Отримати юезра для нього ж самого](#)
# Endpoints

***
### `Patch /v2/users/:userId/verifyStudent`
**Authorization**
```ts

```
**Request options**
```ts

{
  params: {
    state: State;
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
### `Patch /v2/users/:userId/verifySuperhero`
**Authorization**
```ts

```
**Request options**
```ts

{
  params: {
    state: State;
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
### `DELETE /v2/users/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
```

***
### `PATCH /v2/users/:userId`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  params: {
    userId: string,
  },
  body: {
    username?: string;
    state?: State;
    avatar?: string;
    email?: string;
  },
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidEntityIdException: userID
400 InvalidBodyException: username is too short (min: 4)
400 InvalidBodyException: username is too long (max: 30)
400 InvalidBodyException: username can not be empty
400 InvalidBodyException: avatar link is too long (max: 400)
400 InvalidBodyException: given email ist not email
```