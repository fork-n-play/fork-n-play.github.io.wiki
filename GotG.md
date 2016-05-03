# Git of the Goose

**Original**

- 63 or 90 tiles
- end tile: exact amount
- one or two dice
- goose: move again same amount (every 9 tiles)
- bridge: jump forward
- jump backwards
- lose one or more turns
- skull: jump to start

**Timeline Events**

http://codepen.io/Petrosh/pen/xVQNjM?editors=0010

stats

```
135 PushEvent
40 IssueCommentEvent
33 CreateEvent
27 PullRequestEvent
23 PullRequestReviewCommentEvent
24 WatchEvent
9 DeleteEvent
5 MemberEvent 
6 ForkEvent
7 IssuesEvent
3 CommitCommentEvent
2 GollumEvent
1 ReleaseEvent
```

`https://api.github.com/events`

```json
{
  "id": "3967550328",
  "type": "PushEvent",
  "actor": {
    "id": 6163528,
    "login": "dstreett",
    "gravatar_id": "",
    "url": "https://api.github.com/users/dstreett",
    "avatar_url": "https://avatars.githubusercontent.com/u/6163528?"
  },
  "repo": {
    "id": 30939881,
    "name": "dstreett/Super-Deduper",
    "url": "https://api.github.com/repos/dstreett/Super-Deduper"
  },
  "payload": {
    "push_id": 1095015988,
    "size": 1,
    "distinct_size": 1,
    "ref": "refs/heads/develop",
    "head": "e1e58acca0d1ff2ce552536245b3649b3ca972f9",
    "before": "a64248c2555352ee4412e41d6e6c02e314296d3a",
    "commits": [
      {
        "sha": "e1e58acca0d1ff2ce552536245b3649b3ca972f9",
        "author": {
          "email": "streett.david@gmail.com",
          "name": "dstreett"
        },
        "message": "Fixed output errors (tab, interleaved, and SE working properly now) and seg fault",
        "distinct": true,
        "url": "https://api.github.com/repos/dstreett/Super-Deduper/commits/e1e58acca0d1ff2ce552536245b3649b3ca972f9"
      }
    ]
  },
  "public": true,
  "created_at": "2016-05-03T16:35:09Z"
}
```

**Patrons**

- http://codepen.io/Petrosh/pen/vGQPve?editors=0011  
  `[ { name: xxx, imageUrl: xxx, slug: xxx } ]`