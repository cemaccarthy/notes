# A Nomnoml Diagram About Bri

```nomnoml
[<actor id=bri>Bri
] ->likes [<abstract>Music
] -> [<class id=guitar>Guitar]
[bri] -> [<state>Plays
] -> [guitar]
```

```nomnoml
[<actor id=bri>Bri
] - [<state>plays
] -> [<class id=guitar>guitar
] - [<state id=makes>makes
] -> [<class id=music>music]
[bri] - [makes]
```