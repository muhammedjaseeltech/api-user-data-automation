API User Data Automation

Purpose

This n8n workflow fetches user data from a public API and transforms the response into a clean, simplified output.

Workflow

Manual Trigger → HTTP Request → Edit Fields

API Used

JSONPlaceholder Users API:

"https://jsonplaceholder.typicode.com/users/2"

HTTP Request

- Method: GET
- Authentication: None
- Response Format: JSON

Output Fields

The workflow extracts the following fields:

- Name
- Email
- City
- Company

Expressions Used

- Name: "{{ $json.name }}"
- Email: "{{ $json.email }}"
- City: "{{ $json.address.city }}"
- Company: "{{ $json.company.name }}"

Tools Used

- n8n
- JSONPlaceholder API
- Visual Studio Code
- Git
- GitHub

What I Learned

- How to use the HTTP Request node in n8n
- How to send a GET request to a public API
- How to work with JSON API responses
- How to access top-level JSON fields
- How to access nested JSON fields
- How to transform API data using the Edit Fields node
- How to build reusable expressions
- How to test individual nodes and a complete workflow