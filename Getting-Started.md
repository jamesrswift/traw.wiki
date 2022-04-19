_to be completed soon_

## Adding TRAW to your project
To add the library to your project, as with all node modules, simply call the following command in your terminal:
```CMD
npm install --save traw
```

## Getting a TRAW instance up and ready
Simply, getting a TRAW instance is as simple as instantiating it through the constructor, with a valid requestor class. Here is an example below, taken directly from one of the TRAW unit tests:

```typescript
import {traw, passwordGrantRequestor, userAgent} from '../../src'
import variables from "../../mochavariables.json"

let instance : traw = new traw(new passwordGrantRequestor({
    userAgent: new userAgent(
        variables.credentials.useragent.platform,
        variables.credentials.useragent.API,
        variables.credentials.useragent.version,
        variables.credentials.useragent.user
    ),
    username: variables.credentials.login.username,
    password: variables.credentials.login.password,
    client_id: variables.credentials.client.id,
    client_secret: variables.credentials.client.secret
}))
```

That's it! You don't need to do any more calls, TRAW will internally make sure that you are always logged in. There are different requestors available, which you will choose based on the type of app you are making (_e.g._, a script, a mobile app, a website, _etc._). 