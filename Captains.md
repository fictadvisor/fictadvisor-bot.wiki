# Navigation

# Endpoints
### `POST /api/v1/captains/broadcastPending`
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
  }
}
```
**Response body**
```ts
{
  message: string
}
```