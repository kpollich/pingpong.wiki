## ClipperPong API

### Content type

All client requests must contain an `Accept` header that includes `application/vnd.api+json` in the value. In the case of a `POST` or `PATCH` request, the client request must also contain a `Content-Type: application/vnd.api+json` header. All responses will contain a `Content-Type: application/vnd.api+json` header.

### Resource format

All responses will contain either a top level `data` key. In the case of a request for a single resource, the `data` key will contain an object for its value; in the case of a request for a collection of resources, the `data` key will contain an array of objects.

Resources will often contain links to related resources. In some cases the resources will also bundle data for related resources to reduce the number of requests needed to retrieve relevant data.

See [Resource Objects](http://jsonapi.org/format/#document-structure-resource-objects) for detailed information about the structure of resources.

### Status codes

JSON API uses standard HTTP status codes. See [Fetching Data](http://jsonapi.org/format/#fetching) for sample responses with status codes.

## Authentication

All client requests require authentication. Authentication is performed via HTTP Basic authentication using a ClipperPong username and password.

```sh
$ curl -H "Authorization: Basic YOUR-CREDENTIALS" http://clipperpong.xyz/api/matches
```

## Resources

### Players

Sample Data: 

```
{
  "data": [
    {
      "id": "2",
      "type": "players",
      "links": {
        "self": "http://clipperpong.xyz/api/players/2"
      },
      "attributes": {
        "name": "John",
        "wins": 1,
        "losses": 0
      }
    },
    {
      "id": "4",
      "type": "players",
      "links": {
        "self": "http://clipperpong.xyz/api/players/4"
      },
      "attributes": {
        "name": "Jane",
        "wins": 1,
        "losses": 0
      }
    },
    {
      "id": "3",
      "type": "players",
      "links": {
        "self": "http://clipperpong.xyz/api/players/3"
      },
      "attributes": {
        "name": "Tim",
        "wins": 0,
        "losses": 2
      }
    }
  ]
}
```

### Matches

Sample Data:

```
{
  "data": [
    {
      "id": "1",
      "type": "matches",
      "links": {
        "self": "http://clipperpong.xyz/api/matches/1"
      },
      "attributes": {
        "player1-id": 2,
        "player2-id": 3
      },
      "relationships": {
        "games": {
          "links": {
            "self": "http://clipperpong.xyz/api/matches/1/relationships/games",
            "related": "http://clipperpong.xyz/api/matches/1/games"
          }
        }
      }
    },
    {
      "id": "2",
      "type": "matches",
      "links": {
        "self": "http://clipperpong.xyz/api/matches/2"
      },
      "attributes": {
        "player1-id": 4,
        "player2-id": 3
      },
      "relationships": {
        "games": {
          "links": {
            "self": "http://clipperpong.xyz/api/matches/2/relationships/games",
            "related": "http://clipperpong.xyz/api/matches/2/games"
          }
        }
      }
    }
  ]
}
```