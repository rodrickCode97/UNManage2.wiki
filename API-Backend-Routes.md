# Backend Routes
 UN-Managed uses the following API routes to dynamically update the page to create a SPA like UI for certain features.

## User Authentication and Authorization

### Get The Current User 

`Get: api/session`
* Successful Response when User exist (200)
* Successful response when User doesn't exist (200)


### User Log In 
`POST: api/session` 
* Succesful Response (201)
* Error Response: invalid Credentials (401)
* Error Response: Body Validation Error (400)

### User Sign Up 
`Post: api/users `
* Successful Response (201)
* Error Response: User already exists with email or username (500)
* Error Response: Body Validation Error(400)

## Profiles 

### Logged in Users can create a profile 
`Post: api/profiles`
 * Successful Response (200)
 * Error Response: Body Validation Error (400)

### Users that's logged in and created a profile can view there profile 

`Get api/profiles/dashboard `

* Successful response(200)
* Error Response: Body Validation Error (400)

### Users can Update their profile

`PUT: api/profiles/:profileId`
* Successful Repsonse: (200)
* Error Response: Body Validation (400)


### Users can delete profile 

`DELETE: api/profiles/:profileId`

* Successful Response(200)
* Error Response: Profile not Found(404)

## Labs


### Logged In Specified Users can Create a Lab 

`POST: api/labs`
* Successful Response (200)
* Error Response: Body Validation Error (400)



### All Logged in Users can View all Labs

`GET: api/labs`

* Successful Response: (200)
* Successful Response with no Labs (200)

### Specified User Can Update Lab

`PUT: api/labs/:labId `

* Successful Response: (200)
* Error Response: Body Validation Error (400)
* Error Response: List doesn't exist (404)


### Specified User can Delete Lab
`DELETE: api/labs/:labId `

* Successful Response: (200)
* Error Response: Lab doesn't exist (404)


## Vendors 

### Logged In Specified Users can Create a Vendor

`POST: api/vendors`
* Successful Response (200)
* Error Response: Body Validation Error (400)



### All Logged in Users can View all Vendors 

`GET: api/vendors `

* Successful Response: (200)
* Successful Response with no Labs (200)

### Specified User Can Update a Vendor 

`PUT: api/vendors/:vendorId`

* Successful Response: (200)
* Error Response: Body Validation Error (400)
* Error Response: Vendor doesn't exist (404)



### Specified User can Delete a Vendor
`DELETE: api/vendors/:vendorId `

* Successful Response: (200)
* Error Response: Vendor doesn't exist (404)




## Barrels 
### Logged In Specified Users can Create a barrel in a lab  

`POST: api/labs/:labId/barrels`
* Successful Response (200)
* Error Response: Body Validation Error (400)



### All Logged in Users can View all barrels in a lab

`GET: api/labs/:labId/barrels`

* Successful Response: (200)
* Successful Response with no Labs (200)

### Specified User Can Update a barrel in a lab 

`PUT: api/labs/:labId/barrels/:barrelId `

* Successful Response: (200)
* Error Response: Body Validation Error (400)
* Error Response: List doesn't exist (404)
* Error Response: Barrel doesn't exist (404)


### Specified User can Delete a barrel in a lab 
`DELETE: api/labs/labId/barrels/:barrelId `

* Successful Response: (200)
* Error Response: Lab doesn't exist (404)
* Error Response: Barrel doesn't exist (404)
