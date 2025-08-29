# BFHL REST API

This project implements a REST API using Node.js and Express, and is deployed on Vercel.

## Features
- POST endpoint `/bfhl` that accepts an array and returns:
  - Status (`is_success`)
  - User ID (format: `full_name_ddmmyyyy`)
  - Email ID
  - College Roll Number
  - Array of even numbers (as strings)
  - Array of odd numbers (as strings)
  - Array of alphabets (converted to uppercase)
  - Array of special characters
  - Sum of numbers (as string)
  - Concatenation of all alphabetical characters in reverse order with alternating caps

## Example Request
```
POST /bfhl
Content-Type: application/json

{
  "data": ["a", "1", "334", "4", "R", "$"]
}
```

## Example Response
```
{
  "is_success": true,
  "user_id": "john_doe_17091999",
  "email": "john@xyz.com",
  "roll_number": "ABCD123",
  "odd_numbers": ["1"],
  "even_numbers": ["334", "4"],
  "alphabets": ["A", "R"],
  "special_characters": ["$"],
  "sum": "339",
  "concat_string": "Ra"
}
```

 Use the provided Vercel URL for your API endpoint.


## License
MIT
