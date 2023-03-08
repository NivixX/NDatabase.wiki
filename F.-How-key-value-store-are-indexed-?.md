In a key-value store, you can only access the data with the key, but in a lot of cases, we want to retrieve the data using a value's property.
With NDatabase, you can automatically index multiple properties using the `@Indexed`annotation.

**MongoDB** is by design a NoSQL database manager (documents) and natively support field indexes creation, so if you can choose, I would recommend you to use MongoDB as the approach is according to the philosophy of the database.

But if you use a **relational database** such as MySQL, the data structure doesn't support field index natively. However NDatabase will use **denormalization** mecanism in order to index your field.

![MySQL denormalization](https://i.imgur.com/VfFaY5w.png)