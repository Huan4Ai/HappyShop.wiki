## `Users`

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| `_id`        | ObjectId      | unique   |
| `name`       | String        | required             |
| `lastName`       | String        | required|
| `email` | String        | required, unique       |
| `phoneNumber`    | Number        |          |
| `address`  | String          | |
| `country`  | String          | |
| `zipCode`  | String          | |
| `city`  | String          | |
| `state`  | String          | |
| `password`  | String          | required|
| `isAdmin`  | String          | required, default:false|
| `createdAt`  | Datetime          | |
| `updatedAt`  | Datetime          | |


* `One user has many orders`


---

## `Products`

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| `_id`        | ObjectId      | unique   |
| `name`       | String        | required, unique             |
| `description`       | String        | required|
| `category` | String        | required       |
| `count`    | Number        | required         |
| `price`  | Number          | required |
| `rating`  | Number          | |
| `reviewsNumber`  | Number          | |
| `sales`  | Number          | default:0 |
| `attrs`  | Array of Objects          | {key: {type: String}, value: {type: String} |
| `images`  | Array of Objects          | {path: {type: String, required: true}}|
| `reviews`  | Array of Objects          | reference ID for review collection|
| `createdAt`  | Datetime          | |
| `updatedAt`  | Datetime          | |


* `One product has many reviews`
---

## `Categories`

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| `_id`        | ObjectId      | unique   |
| `name`       | String        | required, unique             |
| `description`       | String        | default: "/images/tablets-category.png"|
| `image` | String        | required, unique       |
| `attrs`    | Array of Objects        | { key: { type: String }, value: [{ type: String }] }          |
| `createdAt`  | Datetime          | |
| `updatedAt`  | Datetime          | |


---

## `Orders`

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| `_id`        | ObjectId      | unique   |
| `user`       | Reference ID for user        | required |
| `orderTotal`       | Object        | {itemCount: {type: Number, required: true}, cartSubtotal: {type: Number, required: true}}|
| `cartItems` | Array of Objects        | {name, price, image, quantity, count}       |
| `paymentMethod`    | String        | required          |
| `transactionResult`    | Object        | {status, createTime, amount}          |
| `isPaid`    | Boolean        | required, default:false          |
| `paidAt`    | Date        |           |
| `isDelivered`    | Boolean        | required, default:false          |
| `deliveredAt`    | Date        |           |


* `test eee`
---

## `Reviews`

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| `_id`        | ObjectId      | unique   |
| `comment`       | String        | required |
| `rating`       | Number        | required |
| `user`       | String | reference ID for user collection|
| `createdAt`  | Datetime          | |
| `updatedAt`  | Datetime          | |


* `test eee`
---