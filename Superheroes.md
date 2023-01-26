# Navigation
- [Надіслати запит на становлення супергероєм](#post-apiv1superheroesbroadcastpending)
# Endpoints
### `POST /api/v1/superheroes/broadcastPending`
**Authorization**
```ts

```
**Request options**
```ts
{
  body: {
    id: string,
    telegramId: number,
    firstName: string,
    middleName: string,
    lastName: string,
    groupCode: string,
    dorm: boolean,
  }
}
```
**Response body**
```ts
{
  message: string
}
```