All of these actions are simply the query on one dataset. There will be no new set of APIs to handle these actions. We need to append the query params with the GET method API.


## Sorting
If the client wants to get the sorted list of companies, the GET /companies endpoint should accept multiple sort params in the query.

```typescript
GET /companies?sort=rank // sort the companies by their rank.
 
### Sorts operators
```typescript
GET /companies?sort=rank.asc // sort the companies by their rank in ascending order.
```

|Operators|Utilities|
|---|---|
| asc | Ascending |
| desc | Descending |