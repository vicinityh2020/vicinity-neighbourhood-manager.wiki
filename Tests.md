There have been set up some tests to check some of the functionalities of the platform. There is a special focus on the API. We will see in this section how to run the tests. This functionality is available for the server only. (Navigate to the server root folder to execute the scripts that you will find below)

### Steps to follow:
##### Set up a test db:
(In the section [Platform deployment](https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Deployment-of-the-platform), there is more info regarding how to setup Mongo, create users or add authorisation to access databases)
* Create a clean mongo database. We will assume the name "nmapitest".
* Authorize one user to make use of this database. We will assume user and password to be "test".
* Insert a first user in "users" and organisation in "useraccounts" into the db "nmapitest":

<hr>
<code>db.useraccounts.insert({
    "avatar" : "",
    "location" : "SomeCountry",
    "cid" : "admin-test",
    "name" : "adminCorp",
    "businessId" : "1234-5678",
    "hasNotifications" : [],
    "knowsRequestsTo" : [],
    "knowsRequestsFrom" : [],
    "knows" : [],
    "status" : "active",
    "skinColor" : "blue"
})</code>
<hr>
<code>db.users.insert({
    "email" : "admin@admin.com",
    "occupation" : "Web Master",
    "avatar" : "",
    "name" : "admin",
    "authentication" : {
        "hash" : "$2a$10$EFuFLZGxhfgScAnR/.aj9Osnbw/4sTmHcW2guFesyIChSr8w/bSHC",
        "principalRoles" : [ 
            "user", 
            "administrator", 
            "infrastructure operator", 
            "service provider", 
            "device owner", 
            "system integrator", 
            "devOps", 
            "superUser"
        ]
    },
    "accessLevel" : 2.0,
    "status" : "active"
})</code>
<hr>

* Then update them as follows. Remember to replace the id with ObjectId(" ID OF THE NEW ORGANISATION OR USER ") that you obtained in the previous step:

<hr>
<code>db.useraccounts.update(
      {cid: "admin-test"}, 
      {$set: {
           "accountOf" : [ {
            "id" : < OBTAINED WHEN INSERTING >,
            "extid" : "admin@admin.com"
           }
        ]
     }
  }
)</code>
<hr>
<code>db.useraccounts.update(
      {email : "admin@admin.com"}, 
      {$set: {
           "cid" : {
                 "id" : < OBTAINED WHEN INSERTING >,
                 "extid" : "admin-test"
            }
       }
   }
)</code>
<hr>

* Once the db is ready replace in the package JSON the script test with the following:

<code>"test": "env=test VCNT_MNGR_DB=mongodb://test:test@ < YOUR IP or LOCALHOST > :27017/nmapitest nyc mocha './test/**/*.spec.js'"</code>

* To run the test execute:

<code>npm run test</code>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Platform-evaluation">⬆️</a></div>