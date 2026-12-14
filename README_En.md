Prerequisites: Newman and Allure are already installed.
To run the tests, please execute `run.cmd` from the current folder.

Test Assignment

There is a service available at https://restful-booker.herokuapp.com/apidoc/index.html that provides a REST API for CRUD operations.

Your task is to study the API documentation (https://restful-booker.herokuapp.com/apidoc/index.html) and then develop positive and negative test cases (in a format of your choice, such as an .xlsx file) for the following HTTP endpoints:

/auth (POST)

/booking (POST)

/booking with query parameters (firstname, lastname, checkin, checkout) (GET)

/booking/:id (GET, PUT, PATCH, DELETE)

/ping (GET)

Next, create a Postman collection, incorporate the test cases you developed, and add the necessary assertions in the "Tests" tab.

The service may contain various bugs. If you discover any, please create a bug report—including all relevant sections (steps to reproduce, expected result, actual result, etc.)—in a format of your choice, such as an .xlsx file.

The final deliverable should be a GitHub repository containing:
- The exported Postman collection (in .json format)
- The file containing the test cases
- A bug report (if any bugs are found)