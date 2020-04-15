```resp
SET key value [EX seconds]
```
```resp
GET key value
```
```resp
DEL key
```
```resp
KEYS pattern
```

Example (Using Cli) 
```resp
> SET user.0 fred
"Ok"
> SET user.1 kwame
"Ok"
> SET anotherkey "will expire in a minute" EX 60
"Ok"
> GET user.0
"fred"
> KEYS user.*
"user.0"
"user.1"
> DEL user.1
"Ok"
```
