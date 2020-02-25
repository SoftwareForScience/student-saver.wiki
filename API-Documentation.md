## Table of Contents
* [Get all coupons](https://github.com/SoftwareForScience/student-saver/wiki/_new#get-all-coupon-sites)
* [Search for coupon](https://github.com/SoftwareForScience/student-saver/wiki/_new#search-for-coupon)

### Get all coupons
`GET /sites`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```javascript
[
  {
    "id": 1,
    "site_name": "Spotify",
    "product_name": "Spotify Premium",
    "url": "https://www.spotify.com/nl/student/",
    "thumbnail": "https://www.scdn.co/i/_global/open-graph-default.png",
    "description": "50% studenten korting op Spotify Premium",
    "discount_requirements": null,
    "upvotes": 11,
    "downvotes": 1,
    "createdAt": "2020-02-25T11:34:08.000Z",
    "updatedAt": "2020-02-25T11:35:34.000Z"
  },
  {
    "id": 2,
    "site_name": "Adobe",
    "product_name": "Adobe Creative Cloud",
    "url": "https://www.adobe.com/nl/creativecloud/buy/students.html",
    "thumbnail": "https://www.adobe.com/thumb.800.480.png",
    "description": "65% korting op Adobe Creative Cloud",
    "discount_requirements": null,
    "upvotes": 1,
    "downvotes": 21,
    "createdAt": "2020-02-25T11:34:08.000Z",
    "updatedAt": "2020-02-25T11:34:08.000Z"
  }
]
```

### Search for coupon
`GET /sites/search?query=:query`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```javascript
[
  {
    "id": 1,
    "site_name": "Spotify",
    "product_name": "Spotify Premium",
    "url": "https://www.spotify.com/nl/student/",
    "thumbnail": "https://www.scdn.co/i/_global/open-graph-default.png",
    "description": "50% studenten korting op Spotify Premium",
    "discount_requirements": null,
    "upvotes": 11,
    "downvotes": 1,
    "createdAt": "2020-02-25T11:34:08.000Z",
    "updatedAt": "2020-02-25T11:35:34.000Z"
  },
  {
    "id": 3,
    "site_name": "Microsoft",
    "product_name": "Office 365",
    "url": "https://www.microsoft.com/nl-nl/education/products/office",
    "thumbnail": null,
    "description": "Office 365 gratis",
    "discount_requirements": "Studenten e-mail",
    "upvotes": null,
    "downvotes": null,
    "createdAt": "2020-02-25T11:34:08.000Z",
    "updatedAt": "2020-02-25T11:34:08.000Z"
  }
]
```