# The Data Models for the Application:

##PRIMARY:
These are the main data objects for the system

###Reactor:
This is the detail of the users of the system!
```
{
  "REACTOR": [
    {
      "guid": "935c9637-70a8-4c30-a1c7-4bfc5bfda6f3",
      "gender": "male",
      "email": "romain.hoogmoed@example.com"
      },
      "location": {
        "city": "London",
        "country": "England"
      },
      "login": {
        "username": "XXXXXXXXX",
        "password": "XXXXXXXXX"
      },
      "dob": "1983-07-14",
      "registered": "2010-09-24 02:10:42"
      },
      "picture": {
        "large": "https://randomuser.me/api/portraits/men/83.jpg",
        "medium": "https://randomuser.me/api/portraits/med/men/83.jpg",
        "thumbnail": "https://randomuser.me/api/portraits/thumb/men/83.jpg"
      },
      "nat": "NL"
    }
  ]
}
```

###Project:
This is the detail of the Projects contained within the system!
```
{
  "PROJECT": [
    {
      "guid": "935c9637-70a8-4c30-a1c7-4bfc5bfda6f3",
      "title": "The Big Project",
      "desc": " This is where a detailed pitch for people to get involved",
      "email": "romain.hoogmoed@example.com"
      },
      "location": {
        "city": "London",
        "country": "England"
      },
      "login": {
        "username": "XXXXXXXXX",
        "password": "XXXXXXXXX"
      },
      "registered": "2010-09-24 02:10:42",
      "started": "2010-09-24 02:10:42",
      "completed": "2010-09-24 02:10:42",
      },
      "picture": {
        "large": "https://randomuser.me/api/portraits/men/83.jpg",
        "medium": "https://randomuser.me/api/portraits/med/men/83.jpg",
        "thumbnail": "https://randomuser.me/api/portraits/thumb/men/83.jpg"
      }
    }
  ]
}
```
###Blog:
This is the dissemination of learnt during the completion of the Projects either Domain or Technical!
```
TBD
```


##SECONDARY:
These the data items which link the primary data objects
###Interest:
These are the interest/topics which would be a point of identifying.
```
{
  "PROJECT": [
    {
      "guid": "935c9637-70a8-4c30-a1c7-4bfc5bfda6f3",
      "title": "The Big Project",
      "desc": " This is where a detailed pitch for people to get involved",
      "email": "romain.hoogmoed@example.com"
    },
    {
      "guid": "089c9637-70a8-4c30-g6j7-4bfc5bfda6f3",
      "title": "The AnotherBig Project",
      "desc": " This is where a detailed pitch for people to get involved",
      "email": "romain2.hoogmoed@example.com"
    }]
}
```


###Skills:
These are the Skills/Roles which would be a way of identifying/differencing the various Reactors.
```
{
  "SKILL": [
    {
      "guid": "693c9637-70a8-4c30-a1c7-4bfc5bfda6f3",
      "title": "Lang - java",
      "logo": "https://www.google.co.uk/imgres?imgurl=http%3A%2F%2Fseeklogo.com"
      "desc": " This is the most popular open-source language"
    },
    {
      "guid": "90rt56we-70a8-4c30-a1c7-4bfc5bfda6f3",
      "title": "Lang - python",
      "logo": "https://www.google.co.uk/imgres?imgurl=http%3A%2F%2Fpythonlogo.com"
      "desc": " This is the most popular open-source language for datascience"
    }]
}
```