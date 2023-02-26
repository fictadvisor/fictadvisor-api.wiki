# Navigation
- [Автентифікувати користувача](#post-v2authlogin)
- [Зареєструвати користувача через Телеграм](#post-v2authregisterTelegram)
- [Зареєструвати користувача](#post-v2authregister)
- [Автентифікувати користувача через Телеграм](#post-v2authloginTelegram)
- [Відправити код на відновлення паролю](#post-v2usersforgotPassword)
- [Відновити пароль](#post-v2usersresetPasswordtoken)
- [Оновити пароль в кабінеті](#patch-v2authupdatePassword)
- [Отримати користувача](#get-v2authme)
- [Оновити токен доступу](#patch-v2authrefresh)
- [Відправити лист для підтвердження пошти](#post-v2authregisterverifyEmail)
- [Верифікувати користувача](#post-v2authregisterverifyEmailtoken)
- [Перевірити чи існує за поштою | юзернеймом](#get-v2authverifyIsRegistered) 
- [Перевірити чи є староста в групі](#get-v2authcheckCaptaingroupId)
- [Перевірити чи існує resetToken](#get-v2authcheckResetTokentoken)
- [Перевірити чи зареєстрований в телеграмі](#get-v2authcheckRegisterTelegramtoken)

# Endpoints
***
### `POST /v2/auth/login`
**Authorization**
```ts
```
**Request options**
```ts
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
402 UnauthorizedException: 'The email hasn't verified yet'
```

***
### `POST /v2/auth/registerTelegram`
**Authorization**
```ts
Bearer <Bot Token>
```
**Request options**
```ts
{
  body: {
    token: string,
    telegramId: number,
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
```

***
### `POST /v2/auth/register`
**Authorization**
```ts
```
**Request options**
```ts
{
  body: {
    student:
    {
      groupId: string,
      firstName: string,
      middleName?: string,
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
    },
  },
}
```
**Response body**
```ts
```
**Expected exceptions**
```ts
400 InvalidBodyException: 'Group id can not be empty' 

400 InvalidBodyException: 'First name is not correct (A-Я(укр.)\\-\' ), or too short (min: 2), or too long (max: 40)' 
400 InvalidBodyException: 'First name is empty'

400 InvalidBodyException: 'Middle name is not correct (A-Я(укр.)\\-\' ), or too short (min: 2), or too long (max: 40)'
400 InvalidBodyException: 'Middle name is empty'

400 InvalidBodyException: 'Last name is not correct (A-Я(укр.)\\-\' ), or too short (min: 2), or too long (max: 40)'
400 InvalidBodyException: 'Last name is empty'

400 InvalidBodyException: 'Username is not correct (a-zA-Z0-9_), or too short (min: 2), or too long (max: 40)'
400 InvalidBodyException: 'Username is empty'

400 InvalidBodyException: 'Email is not an email'
400 InvalidBodyException: 'Email is empty'

400 InvalidBodyException: 'Password is not correct (A-Za-z, at least one capital letter; at least one specific character; at least one digit), or too short (min: 8) or too long (max: 50)'
400 InvalidBodyException: 'password is empty'

400 InvalidBodyException: 'first_name can not be empty'
400 InvalidBodyException: 'hash can not be empty'  
400 InvalidBodyException: 'photo_url can not be empty'
400 InvalidBodyException: 'username can not be empty'
```

***
### `POST /v2/auth/loginTelegram`
**Authorization**
```ts
```
**Request options**
```ts
{
  body: {
    auth_date: number,
    first_name: string,
    hash: string,
    id: number,
    last_name: string,
    photo_url: string,
    username: string,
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
400 InvalidBodyException: 'first_name can not be empty'
400 InvalidBodyException: 'hash can not be empty'  
400 InvalidBodyException: 'photo_url can not be empty'
400 InvalidBodyException: 'username can not be empty'
```

***
### `PATCH /v2/auth/refresh`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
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
### `PATCH /v2/auth/updatePassword`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
{
  body: {
    oldPassword: string,
    newPassword: string,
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
400 InvalidBodyException: 'Password is not correct (A-Za-z, at least one capital letter; at least one specific character; at least one digit), or too short (min: 8) or too long (max: 50)' 
400 InvalidBodyException: 'Password is empty'

400 InvalidEntityIdException: 'user with such id is not found'

401 UnauthorizedException: 'The password is incorrect'

400 PasswordRepeatException: 'The passwords are the same'
```

***
### `GET /v2/auth/me`
**Authorization**
```ts
Bearer <JWT AccessToken>
```
**Request options**
```ts
```
**Response body**
```ts
{
  id: string,
  telegramId: number,
  username: string
  email: string, 
  firstName: string, 
  lastName: string, 
  middleName: string, 
  avatar: string,  
  group: {
    id: string, 
    code: string,
    role: "STUDENT" | "CAPTAIN" | "MODERATOR",
  },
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
400 InvalidBodyException: 'Email is not an email'
400 InvalidBodyException: 'Email is empty'
```

***
### `POST /v2/users/resetPassword/:token`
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