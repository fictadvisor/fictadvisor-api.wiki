# Navigation
- [Зареєструвати користувача](#post-v2authregister)
- [Автентифікувати користувача](#post-v2authlogin)
- [Автентифікувати користувача через Телеграм](#post-v2authloginTelegram)
- [Відправити код на відновлення паролю](#post-v2usersforgotPassword)
- [Відновити пароль](#post-v2usersresetPasswordtoken)
- [Оновити пароль в кабінеті](#patch-v2authupdatePassword)
- [Оновити токен доступу](#patch-v2authrefresh)
- [Відправити лист для підтвердження пошти](#post-v2authregisterverifyEmail)
- [Верифікувати користувача](#post-v2authregisterverifyEmailtoken)
- [Перевірити чи існує за поштою | юзернеймом](#get-v2authverifyIsRegistered)

# Endpoints
### `POST /v2/auth/register`
**Authorization**
```ts

```
**Request options**
```ts
{
  student?:
  {
    groupId: string,
    firstName: string,
    middleName: string,
    lastName: string,
    isCaptain: boolean
  },
  user:
  {
    username: string,
    email: string,
    password: string,
  },
  telegram?:
  {
    auth_date: number,
    first_name: string,
    hash: string,
    id: number,
    last_name: string,
    photo_url: string,
    username: string,
  }
}
```
**Response body**
```ts
{
  refreshToken: string,
  accessToken: string,
}
```
**Expected exceptions**
```ts

```

***
### `POST /v2/auth/login`
**Authorization**
```ts

```
**Request options**
```ts
{
  username: string,
  password: string
}
```
**Response body**
```ts
{
  refreshToken: string,
  accessToken: string,
}
```
**Expected exceptions**
```ts
402 UnauthorizedException: The email hasn't verified yet
```

***
### `POST /v2/auth/loginTelegram`
**Authorization**
```ts

```
**Request options**
```ts
{
  auth_date: number;
  first_name: string;
  hash: string;
  id: number;
  last_name: string;
  photo_url: string;
  username: string;
}
```
**Response body**
```ts
{
  refreshToken: string,
  accessToken: string,
}
```
**Expected exceptions**
```ts

```

***
### `POST /v2/users/forgotPassword`
**Authorization**
```ts

```
**Request options**
```ts
{
  email: string
}
```
**Response body**
```ts
{

}
```
**Expected exceptions**
```ts

```

***
### `POST /v2/users/resetPassword/:token`
**Authorization**
```ts

```
**Request options**
```ts
{

}
```
**Response body**
```ts
{
  password: string
}
```
**Expected exceptions**
```ts

```

***
### `PATCH /v2/auth/updatePassword`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  oldPassword: string,
  newPassword: string,
}
```
**Response body**
```ts
{
  refreshToken: string,
  accessToken: string,
}
```
**Expected exceptions**
```ts
400 PasswordRepeatException: The passwords are the same
```

***
### `PATCH /v2/auth/refresh`
**Authorization**
```ts
Bearer <JWT RefreshToken>
```
**Request options**
```ts
{

}
```
**Response body**
```ts
{
  accessToken: string,
}
```
**Expected exceptions**
```ts

```

***
### `Post /v2/auth/register/verifyEmail`
**Authorization**
```ts

```
**Request options**
```ts
{
  body: {
    email: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
429 TooManyActionsException: 'Too many actions. Try later'
```

***
### `Post /v2/auth/register/verifyEmail/:token`
**Authorization**
```ts

```
**Request options**
```ts
{
  params: {
    token: string,
  }
}
```
**Response body**
```ts

```
**Expected exceptions**
```ts
400 InvalidVerificationTokenException: 'Verification token is expired or invalid'
```

***
### `Get /v2/auth/verifyIsRegistered`
**Authorization**
```ts

```
**Request options**


****Query****
```ts

{
  params: {
    username?: string;
    email?: string;
  }
}
```
**Response body**
```ts
true | false
```
**Expected exceptions**
```ts
```