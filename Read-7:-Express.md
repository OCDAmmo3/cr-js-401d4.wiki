Express is something that happens in the middleware. Middleware is something that we haven't talked about much, but it's the piece between the client and server, and it kinda does some last minute situating for the server. Like if data wants to go through, it's sent from the user, through the middleware, then to the server. This is, however, also what we use for much of our server functions.

``` javascript
const express = require('express');
const app = express();
```

From that small chunk of code, you'll end up building your server. You'll use app.get, app.post, app.use, and probably more beyond that. It's what you use to tell your server what you want. It's your communication between human and computer. However you want to think of it, everything goes through middleware as it's sent to a server.