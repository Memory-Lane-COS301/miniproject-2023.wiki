# Overview

This document will serve as the single source of truth for all established
contracts. It is an ongoing collaboration between frontend, backend and
integration teams, and must be regularly reviewed to guarantee that the contract
specifications remain up-to-date and meet the requirements of both teams.

The interfaces to be used by both the backend and frontend will be defined in
the `libs/api` directory.

* Interfaces are defined under `libs/api/feature/util/interfaces`
* Requests are defined under `libs/api/feature/util/requests`
* Responses are defined under `libs/api/feature/util/responses`

# App Interfaces

## Profiles

### Interfaces
### Requests
### Responses

---

## Memories

> @mp/api/memories/util

### Interfaces

```ts
IMemory {
  userId: string | null | undefined;
  displayName: string | null | undefined;
  title?: string | null | undefined;
  description?: string | null | undefined;
  created?: Timestamp | null | undefined;
  imgUrl: string | null | undefined;
  alive: boolean | null | undefined;
  time: number | null | undefined;
  comments: IComment[] | null | undefined;
}
```

### Requests

```ts
ICreateMemoryRequest {
  memory: IMemory;
}
```

### Responses

```ts
ICreateMemoryResponse {
  memory: IMemory;
}
```

---

## Comments

> @mp/api/comments/util

### Interfaces

```ts
IComment {
  userId: string | null | undefined;
  displayName: string | null | undefined;
  imgUrl: string | null | undefined;
  text: string | null | undefined;
  created: Timestamp | null | undefined;
}
```

### Requests

```ts
ICreateCommentRequest {
  comment: IComment;
}
```

```ts
IUpdateCommentRequest {
  comment: IComment;
}
```

### Responses

```ts
ICreateCommentResponse {
  comment: IComment;
}
```

```ts
IUpdateCommentResponse {
  comment: IComment;
}
```