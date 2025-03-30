All of these actions are simply the query on one dataset.  
There will be no new set of APIs to handle these actions.  
We need to append the query params with the GET method API.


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

## Filtering
For filtering the dataset, we can pass various options through query params.

```typescript
GET /companies?category=banking&location=switzerland // filter the companies list data with the company category of Banking and where the location is Switzerland.
```

### Filter operators
```typescript
GET /companies?category=ne:banking // filter the companies list data with the company category which isn't Banking and where the location is India.
```

| Operators | Utilities | 
| -- | -- | 
|    | Equal to |
| ne | Not equal to |
| gt | Greater than |
| ge | Greater than or equal to |
| lt | Less than |
| le | Less than or equal to |

## Searching
When searching the company name in companies list

```typescript
GET /companies?search=rbalet
```

## Pagination
When the dataset is too large, we divide the data set into smaller chunks, which helps in improving the performance and is easier to handle the response.

```typescript
GET /companies?page=23 // get the list of companies on 23rd page.
```

### Using infinite scroll
#### Cursor bases
```typescript
GET /companies?limit=20&cursor=12345
```