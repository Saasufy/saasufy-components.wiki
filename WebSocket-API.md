# WebSocket API

## Overview

Saasufy exposes a powerful WebSocket API which allows you to integrate with your Saasufy service in complex ways; it supports CRUD operations and subscriptions for data changes. This API can be used to build custom components which interact with Saasufy data or to integrate with third-party services.

## CRUD API

The Saasufy WebSocket CRUD API is implemented on top of the SocketCluster protocol.

It is recommended to use the `socketcluster-client` library: http://npmjs.org/socketcluster-client
All CRUD operations can be invoked on a client socket like this:

```js
await clientSocket.invoke('crud', queryObject);
```

The format of the `queryObject` for various operations is shown below.

### Read collection view
```json
{
    "action": "read",
    "type": "Model",
    "offset": 0,
    "view": "accountCustomPositionView",
    "viewParams": {
        "accountId": "180fe989-f09b-489d-a74a-fcaf694fb798"
    },
    "pageSize": 100
}
```

### Create model instance
```json
{
    "action": "create",
    "type": "Product",
    "value": {
        "name": "Pixel 7",
        "brand": "Google",
        "categoryName": "Electronics"
    }
}
```

### Delete model instance
```json
{
    "action": "delete",
    "type": "Product",
    "id": "2201ec45-1c7c-4a5f-8432-1015b7fc4b92"
}
```

### Read model field
```json
{
    "action": "read",
    "type": "Product",
    "id": "2201ec45-1c7c-4a5f-8432-1015b7fc4b92",
    "field": "name"
}
```

### Update model field
```json
{
    "action": "update",
    "type": "Product",
    "id": "2201ec45-1c7c-4a5f-8432-1015b7fc4b92",
    "field": "name",
    "value": "Pixel 7"
}
```

### Delete model field
```json
{
    "action": "delete",
    "type": "Product",
    "id": "2201ec45-1c7c-4a5f-8432-1015b7fc4b92",
    "field": "qty"
}
```