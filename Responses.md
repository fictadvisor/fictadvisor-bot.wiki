# Navigation
- [Надіслати запит на підтвердження відгуку](#post-apiv1responsesbroadcastpending)
# Endpoints
### `POST /api/v1/responses/broadcastPending`
**Authorization**
```ts
Telegram <Bot Token>
```
**Request options**
```ts
{
  body: {
    disciplineTeacherId: string,
    subject: string,
    teacherName: string,
    userId: string,
    response: string,
    questionId: string,
  }
}
```
**Response body**
```ts
{
  message: string
}
```