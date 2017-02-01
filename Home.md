## Trinjer API:

### Registration ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Authentication ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/register/`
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

### Search by email ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/accounts/search/searchByEmail?email={email}`

`GET`

Response payload:
```
{
  "_embedded": {
    "accounts": [
      {
        "id": 1190,
        "username": "test",
        "email": "test.mailbox@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-31T16:58:05.973",
        "isConfirmed": false,
        "isTemp": false,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/accounts/1190"
          },
          "account": {
            "href": "http://localhost:8080/api/accounts/1190"
          },
          "projects": {
            "href": "http://localhost:8080/api/accounts/1190/projects"
          },
          "projectOwned": {
            "href": "http://localhost:8080/api/accounts/1190/projectOwned"
          },
          "projectInvitations": {
            "href": "http://localhost:8080/api/accounts/1190/projectInvitations"
          },
          "projectRequests": {
            "href": "http://localhost:8080/api/accounts/1190/projectRequests"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/accounts/1190/projectAccountPermissions"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/accounts/search/searchByEmail?email=test"
    }
  }
}
```

### Search by username ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/accounts/search/searchByUsername?username={username}`

`GET`

Response payload:
```
{
  "_embedded": {
    "accounts": [
      {
        "id": 1190,
        "username": "ajoshiblabla",
        "email": "ajoshibla.mailbox@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-31T16:58:05.973",
        "isConfirmed": false,
        "isTemp": false,
        "_links": {
          "self": {
            "href": "http://localhost:8080/api/accounts/1190"
          },
          "account": {
            "href": "http://localhost:8080/api/accounts/1190"
          },
          "projects": {
            "href": "http://localhost:8080/api/accounts/1190/projects"
          },
          "projectOwned": {
            "href": "http://localhost:8080/api/accounts/1190/projectOwned"
          },
          "projectInvitations": {
            "href": "http://localhost:8080/api/accounts/1190/projectInvitations"
          },
          "projectRequests": {
            "href": "http://localhost:8080/api/accounts/1190/projectRequests"
          },
          "projectAccountPermissions": {
            "href": "http://localhost:8080/api/accounts/1190/projectAccountPermissions"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/api/accounts/search/searchByUsername?username=test"
    }
  }
}
```

### Create project ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/register/`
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

### Invite to project by email ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/register/`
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

### Join project ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Owned projects ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Project outbox invitations ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Project inbox invitations ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Project members ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Project requests ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Project invitations ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Confirm project invitation ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Confirm project request ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Refuse project inbox invitation ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Refuse project invitation ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Kick from project  ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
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

### Create milestone ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/{memberId}/createMilestone/{projectId}`

`POST`

Request header:
`x-auth-token`

Request payload:
```
{
	"description": "parent",
	"type": "MILESTONE",
	"startDate": "2017-10-10",
	"endDate": "2017-12-12"
}
```

Response payload:
```
{
  "id": 1231,
  "description": "parent",
  "startDate": "2017-10-10",
  "endDate": "2017-12-12",
  "project": {
    "id": 1202,
    "name": "testproject",
    "isVisible": true,
    "projectOwner": {
      "id": 1110,
      "username": "test",
      "email": "test.mailbox@gmail.com",
      "credentials": {},
      "createdTime": "2017-01-17T16:45:19.711",
      "isConfirmed": false,
      "isTemp": false
    }
  },
  "type": "MILESTONE",
  "parentMilestone": null
}
```

### Create sprint ![ok](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSuyCTDnooMw83OGTs_ZQf6C5SlTaZmeEmUT65TyPj6JXot-O9l7w)
`/api/{memberId}/addChildMilestone/{projectId}/{parentMilestoneId}`

`POST`

Request header:
`x-auth-token`

Request payload:
```
{
	"description": "child",
	"type": "SPRINT",
	"startDate": "2017-10-10",
	"endDate": "2017-12-12"
}
```

Response payload:
```
{
  "id": 1250,
  "description": "child",
  "startDate": "2017-10-10",
  "endDate": "2017-12-12",
  "project": {
    "id": 1202,
    "name": "testproject",
    "isVisible": true,
    "projectOwner": {
      "id": 1110,
      "username": "test",
      "email": "test.mailbox@gmail.com",
      "credentials": {},
      "createdTime": "2017-01-17T16:45:19.711",
      "isConfirmed": false,
      "isTemp": false
    }
  },
  "type": "SPRINT",
  "parentMilestone": {
    "id": 1231,
    "description": "parent",
    "startDate": "2017-10-10",
    "endDate": "2017-12-12",
    "project": {
      "id": 1202,
      "name": "testproject",
      "isVisible": true,
      "projectOwner": {
        "id": 1110,
        "username": "test",
        "email": "test.mailbox@gmail.com",
        "credentials": {},
        "createdTime": "2017-01-17T16:45:19.711",
        "isConfirmed": false,
        "isTemp": false
      }
    },
    "type": "MILESTONE",
    "parentMilestone": null
  }
}
```