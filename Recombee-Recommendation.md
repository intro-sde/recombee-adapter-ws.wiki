## https://sde-recombee-adapter-ws.herokuapp.com/recombee/recommendation/

  `GET /item_based` `[itemId, count, userId, userImpact, filter]` Returns a number of item based recommendation with respect to item with given id and considering filter, which is a ReQL query.

Success Response:

Code: `200 `
Content: 
```json
[
 {
  "id":"002i",
  "values":
   {
    "itemId":"002i",
    "item-name":"other-item"
   }
  }
]