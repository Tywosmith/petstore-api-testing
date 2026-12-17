# Petstoreswagger-
API testing project using Postman and Newman
# Petstore API Testing Project

## Project Overview
This project focuses on testing the Petstore REST API using Postman and Newman. It covers API request execution, response validation, HTTP methods and basic API test automation.

Application Under Test
- API: Swagger Petstore
- Documentation: https://petstore.swagger.io/
- Testing Tools: Postman, Newman
- Programming Language: JavaScript

Testing Scope

The project covers the following HTTP methods:

- GET – Retrieve resources
- POST – Create new resources
- PUT – Update existing resources
- DELETE – Remove resources

Testing Activities
- API endpoint validation
- Request and response validation
- HTTP status code verification
- Response body assertions
- Positive and negative testing
- API collection execution using Newman

 Tools Used
- Postman
- Newman
- JavaScript
- Git and GitHub

Project Structure
- `Petstore.postman_collection.json` – Exported Postman collection
- `test-reports/` – Newman execution reports

How to Run the Tests

1. Install Node.js and Newman.
2. Clone this repository.
3. Navigate to the project directory.
4. Execute:

```bash
newman run Petstore.postman_collection.json
```

## Author
QA Engineer | Manual Testing | API Testing | Playwright Automation
