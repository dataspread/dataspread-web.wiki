# GetBooks

    GET /api/getBooks
    
Returns a list of [Book] names that is owned or shared with the current user.

## Parameters

no parameters required

## Example
### Request

    GET https://localhost:8080/api/getBooks
    
### Response
``` json
{
    "books": [
        "GPA",
        "strike_locations",
        "global_inflation_rates",
        "tuition_waivers"
    ]
}
```

[Book]: README.md