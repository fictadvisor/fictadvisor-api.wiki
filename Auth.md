# Navigation
- [Оновити токен доступу](#patch-v2authrefresh)
- [Відправити лист для підтвердження пошти](#post-v2authregisterverifyEmail)
- [Верифікувати користувача](#post-v2authregisterverifyEmailtoken)
- [Перевірити чи існує за поштою | юзернеймом](#get-v2authverifyIsRegistered) 
- [Перевірити чи є староста в групі](#get-v2authcheckCaptaingroupId)
- [Перевірити чи існує resetToken](#get-v2authcheckResetTokentoken)
- [Перевірити чи зареєстрований в телеграмі](#get-v2authcheckRegisterTelegramtoken)

# Endpoints
***
### `POST /v2/auth/resetPassword/:token`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    token: string,
  },
  body: {
    password: string,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Password is not correct (A-Za-z, at least one capital letter; at least one specific character; at least one digit), or too short (min: 8) or too long (max: 50)'
400 InvalidBodyException: 'Password is empty'

400 InvalidResetTokenException: 'Reset token is expired or invalid'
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
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Email is not email'

400 NotRegisteredException: 'This email is not registered yet'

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
  },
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
400 InvalidVerificationTokenException: 'Verification token is expired or invalid'
```

***
### `Get /v2/auth/verifyIsRegistered`
**Authorization**
```ts
```
**Request options**
```ts
{
  query: {
    username?: string,
    email?: string,
  },
}
```
**Response body**
```ts
true | false
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Username is not correct (a-zA-Z0-9_), or too short (min: 2), or too long (max: 40)' 
400 InvalidBodyException: 'Username is empty'

400 InvalidBodyException: 'Email is not email'
400 InvalidBodyException: 'Email is empty'
```

***
### `Get /v2/auth/checkCaptain/:groupId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    groupId: string,
  },
}
```
**Response body**
```ts
true | false
```
**Expected exceptions**
```ts
```

***
### `Get /v2/auth/checkResetToken/:token`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    token: string,
  },
}
```
**Response body**
```ts
{
  isAvailable: boolean,
}
```
**Expected exceptions**
```ts
```

***
### `Get /v2/auth/checkRegisterTelegram/:token`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    token: string,
  },
}
```
**Response body**
```ts
{
  isRegistered: boolean,
}
```
**Expected exceptions**
```ts
```