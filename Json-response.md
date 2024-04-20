_Inspired from [google standards](https://google.github.io/styleguide/jsoncstyleguide.xml)_

We try here to balance ease of use for consumers with commitment of stability from the provider.


## Response
### Get item / attributes
 
```typescript
{
  attributes?: {
    id: number,
    title?: string,
    subTitle?: string,
    description?: string,
    /* ... */
    items?: any[{
      /* attributes */
    }],
  },

  // ApiError
  error?: {
    _status: number,
    message?: string,
    details?: string
  }
}
```

### Get items
```typescript
{
  items?: any[{
    /* attributes */
  }],

  // ApiError
  error?: {
    _status: number,
    message?: string,
    details?: string
  }
}
```

## Attributes
### MUST contain
Those top-level members, which are strings
* id
 

### MAY contain
* title
* subTitle
* description
* content
* ... @TODO
* items : is always the last attribute

## JSON Structure & Reserved Property Names
The following names have to be used but are not required.  
The order should also be respected.

 
```typescript
"response": {
  "apiVersion"?: string,
  "context"?: string,
  "id"?: string ,
  "method"?: string,
  "messages": [],
  "attributes"?: {
    "id": string,
    "foreignKeyId"?: string,
    "type"?: string,
    "title"?: string,
    "subTitle"?: string,
    "description"?: string,
    "content"?: string, 
    "fields"?: string,
    "etag"?: string,
    "lang"?: string,
    "updated"?: string, // date formatted RFC 3339
    "deleted"?: boolean,
    "currentItemCount"?: number,
    "itemsPerPage"?: number,
    "startIndex"?: number,
    "totalItems"?: number,
    "pageIndex"?: number,
    "totalPages"?: number,
    "pageLinkTemplate"?: string,
    "next"?: {},
    "nextLink"?: string,
    "previous"?: {},
    "previousLink"?: string,
    "self"?: {},
    "selfLink"?: string,
    "edit"?: string,
    "editLink"?: string,
    "translations": [],
    "items"?: []
  },
  "items"?: [],
  "error"? : {
    "code": number,
    "message"?: string,
    "errors"?: error[]
  }
}
```