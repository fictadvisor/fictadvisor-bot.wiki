# Navigation
- [Надіслати запит на становлення студентом](#post-apiv1studentsbroadcastpending)
# Endpoints
### `POST /api/v1/students/broadcastPending`
**Authorization**
```ts

```
**Request options**
```ts
{
  body: {
    id: string,
    telegramId: number,
    captainTelegramId: number,
    firstName: string,
    middleName: string,
    lastName: string,
    groupCode: string,
  }
}
```
**Response body**
```ts
{
  message: string
}
```