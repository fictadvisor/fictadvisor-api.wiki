# Endpoints


### `GET /v2/questions/:questionId`
**Authorization**
```ts
```
**Request options**
```ts
{
  params: {
    questionId: string,
  }
}
```
**Response body**
```ts
{
  question: {
    id: string,
    category: string,
    name: string,
    description: string,
    text: string,
    isRequired: boolean,
    criteria: string,
    type: QuestionType,
  }  
}
```
***
### `POST v2/questions`
**Authorisation**