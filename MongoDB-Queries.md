All distinct values of a specific key (mongosh):
```
db.noFluffJobsRawListOffer.distinct("offer.seniority")
```

`{"offer.experienceLevel": "mid"}`

### And operator
`{ $and: [ { "offer.experienceLevel": "mid", "offer.workplaceType": "hybrid" } ] }`
#### By date
`{ $and: [ { "offer.publishedAt": "2024-07-27T15:00:38.890Z"} ] }`


## Links
* [Spring Boot MongoDB Query Examples](https://javatechonline.com/spring-boot-mongodb-query-examples/)