_The URL is a sentence, where resources are nouns and hTTP methods are verbes_

## Get
* Requests data from the resource and should **not** produce **any side effects**.
```javascript
GET /companies/3/employees // returns list of all employees from company 3
```

## POST
* **Create** a resource in the database, mostly when a web form is submitted.
* Is [non-idempotent](https://en.wikipedia.org/wiki/Idempotence#Computer_science_meaning)
```javascript
POST /companies/3/employees // creates a new Employee of company 3.
```

## PUT
* **Updates** resource or **creates** the resource, if it doesn't exist.
```javascript
PUT /companies/3/employees/john // request the server to update, or create if doesn't exist
```

## DELETE
* **Removes** resources from the database or its instance
```javascript
DELETE /companies/3/employees/john/ // will request the server to delete john resource from the employees
```