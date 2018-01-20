## https://sde-recombee-adapter-ws.herokuapp.com/recombee/recommendation/

  `GET /item_based` `[itemId, count, userId, userImpact, filter, properties]` Returns a number of item based recommendation with respect to item with given id and considering filter, which is a ReQL query. Properties are comma separated attribute names.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "id": "15",
    "values": {
      "itemId": "15",
      "address": null,
      "city": "Rome",
      "name": "Staff/Donor Journey-Italy 2018",
      "rating": null,
      "topic": "Unclassified",
      "from": "2018-03-31T09:00:00Z",
      "to": "2018-04-06T12:00:00Z",
      "type": "activity"
    }
  }
]
```
---
  `GET /user_based` `[userId, count, filter, properties]` Returns a number of user based recommendation with respect to user with given id and considering filter, which is a ReQL query. Properties are comma separated attribute names.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "id": "107",
    "values": {
      "itemId": "107",
      "address": null,
      "city": "Toscana",
      "rating": null,
      "name": "Normodotati - Iscrizione di squadra € 15",
      "topic": "Cycling",
      "from": "2019-07-06T22:00:00Z",
      "to": "2019-07-07T21:59:59Z",
      "type": "activity"
    }
  }
]
```
