## Trinjer API:

### Registration
`/api/register/`

`POST`

Request payload:
```
{
	"username": "testusername",
	"password": "testpassword",
	"email": "testemail"
}
```

Response payload:
```
{
  "id": 10,
  "username": "testusername",
  "email": "testemail",
  "credentials": {},
  "createdTime": "2017-01-31T13:07:51.573",
  "isConfirmed": false,
  "isTemp": false
}
```

### Authentication
`/api/authenticate/`

`POST`

Request payload:
```
{
	"username": "testusername",
	"password": "testpassword",
	"email": "testemail"
}
```

Response payload:
```
{
  "account": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:07:51.573",
    "isConfirmed": false,
    "isTemp": false
  },
  "token": "dGVzdHVzZXJuYW1lOjE0ODY0NjYxNjMyMjA6UHNpVERJQXUvRWY0aFFFZ0tUb3p6dz09"
}
```

### Create project
`/api/{accountId}/createProject`

`POST`

Request header:
`x-auth-token`

Request payload:
```
{
	"name":"testProject",
	"isVisible": true
}
```

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:07:51.573",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Invite to project by email
`/api/{accountId}/inviteProjectEmail/{projectId}?email={inviteeEmail}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:07:51.573",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Join project
`/api/{accountId}/joinProject/{projectId}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Owned projects
`/api/accounts/{accountId}/projectOwned`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "projects": [
      {
        "id": 20,
        "name": "testProject",
        "isVisible": true,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "project": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "milestones": {
            "href": "http://localhost:8080/api/projects/20/milestones"
          },
          "outboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/outboxInvitations"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/projects/20/projectAccountPermissions"
          },
          "members": {
            "href": "http://localhost:8080/api/projects/20/members"
          },
          "inboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/inboxInvitations"
          },
          "projectAccountProfiles": {
            "href": "http://localhost:8080/api/projects/20/projectAccountProfiles"
          },
          "projectOwner": {
            "href": "http://localhost:8080/api/projects/20/projectOwner"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/accounts/10/projectOwned"
    }
  }
}
```

### Project outbox invitations
`/api/projects/{projectId}/outboxInvitations`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "accounts": [
      {
        "id": 11,
        "username": "test",
        "email": "test@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-31T13:26:12.637",
        "isConfirmed": false,
        "isTemp": false,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "account": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "projects": {
            "href": "http://localhost:8080/api/accounts/11/projects"
          },
          "projectInvitations": {
            "href": "http://localhost:8080/api/accounts/11/projectInvitations"
          },
          "projectOwned": {
            "href": "http://localhost:8080/api/accounts/11/projectOwned"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/accounts/11/projectAccountPermissions"
          },
          "projectRequests": {
            "href": "http://localhost:8080/api/accounts/11/projectRequests"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/projects/20/outboxInvitations"
    }
  }
}
```

### Project inbox invitations
`/api/projects/{projectId}/inboxInvitations`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "accounts": [
      {
        "id": 11,
        "username": "test",
        "email": "test@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-31T13:26:12.637",
        "isConfirmed": false,
        "isTemp": false,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "account": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "projects": {
            "href": "http://localhost:8080/api/accounts/11/projects"
          },
          "projectInvitations": {
            "href": "http://localhost:8080/api/accounts/11/projectInvitations"
          },
          "projectOwned": {
            "href": "http://localhost:8080/api/accounts/11/projectOwned"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/accounts/11/projectAccountPermissions"
          },
          "projectRequests": {
            "href": "http://localhost:8080/api/accounts/11/projectRequests"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/projects/20/outboxInvitations"
    }
  }
}
```

### Project members
`/api/projects/{projectId}/members`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "accounts": [
      {
        "id": 11,
        "username": "test",
        "email": "test@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-31T13:26:12.637",
        "isConfirmed": false,
        "isTemp": false,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "account": {
            "href": "http://localhost:8080/api/accounts/11"
          },
          "projects": {
            "href": "http://localhost:8080/api/accounts/11/projects"
          },
          "projectInvitations": {
            "href": "http://localhost:8080/api/accounts/11/projectInvitations"
          },
          "projectOwned": {
            "href": "http://localhost:8080/api/accounts/11/projectOwned"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/accounts/11/projectAccountPermissions"
          },
          "projectRequests": {
            "href": "http://localhost:8080/api/accounts/11/projectRequests"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/projects/20/members"
    }
  }
}
```

### Project requests
`/api/accounts/{accountId}/projectRequests`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "projects": [
      {
        "id": 20,
        "name": "testProject",
        "isVisible": true,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "project": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "milestones": {
            "href": "http://localhost:8080/api/projects/20/milestones"
          },
          "outboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/outboxInvitations"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/projects/20/projectAccountPermissions"
          },
          "members": {
            "href": "http://localhost:8080/api/projects/20/members"
          },
          "inboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/inboxInvitations"
          },
          "projectAccountProfiles": {
            "href": "http://localhost:8080/api/projects/20/projectAccountProfiles"
          },
          "projectOwner": {
            "href": "http://localhost:8080/api/projects/20/projectOwner"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/accounts/11/projectRequests"
    }
  }
}
```

### Project invitations
`/api/accounts/{accountId}/projectInvitations`

`GET`

Request header:
`x-auth-token`

Response payload:
```
{
  "_embedded": {
    "projects": [
      {
        "id": 20,
        "name": "testProject",
        "isVisible": true,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "project": {
            "href": "http://localhost:8080/api/projects/20"
          },
          "milestones": {
            "href": "http://localhost:8080/api/projects/20/milestones"
          },
          "outboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/outboxInvitations"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/projects/20/projectAccountPermissions"
          },
          "members": {
            "href": "http://localhost:8080/api/projects/20/members"
          },
          "inboxInvitations": {
            "href": "http://localhost:8080/api/projects/20/inboxInvitations"
          },
          "projectAccountProfiles": {
            "href": "http://localhost:8080/api/projects/20/projectAccountProfiles"
          },
          "projectOwner": {
            "href": "http://localhost:8080/api/projects/20/projectOwner"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/accounts/11/projectRequests"
    }
  }
}
```

### Confirm project invitation
`/api/{accountId}/confirmProjectInvitation/{projectId}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Confirm project request
`/api/{ownerAccountId}/confirmProjectInboxInvitation/{projectId}/{applicantId}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Refuse project inbox invitation
`/api/{ownerAccountId}/refuseProjectInboxInvitation/{projectId}/{applicantId}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Refuse project invitation
`/api/{accountId}/refuseProjectInvitation/{projectId}/`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```

### Kick from project
`/api/{ownerId}/kickFromProject/{projectId}/{memberId}`

`POST`

Request header:
`x-auth-token`

Response payload:
```
{
  "id": 20,
  "name": "testProject",
  "isVisible": true,
  "projectOwner": {
    "id": 10,
    "username": "testusername",
    "email": "testemail",
    "credentials": {},
    "createdTime": "2017-01-31T13:25:58.923",
    "isConfirmed": false,
    "isTemp": false
  }
}
```