```
<===
Clients Service
===>

/companies
  GET
  - userId
    > 404 'NOT FOUND' // No user found
    > 200 'OK'        // Found matching user
      [
        {
          companyId,
          environment,
          location,
          adminKey
        }
      ]

/company/{companyId}
  PUT
  - environment
  - location
  - adminKey
    > 200 'OK'          // Updated a record
    > 201 'CREATED'     // Created a record
    > 400 'BAD REQUEST' // Missing parameters

/user/authenticate
  GET
  - username
  - password
    > 403 'FORBIDDEN' // Bad credentials
    > 200 'OK'        // Authentication successful
      {
        userId,
        token
      }
```