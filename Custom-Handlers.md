## Vineless Custom Handlers
* Vineless supports writing your own handler for processing the license generation and key parsing
## Writing a custom handler
* Write a JS file to `lib/customhandlers/<handler_name>.js` with the following content:

```js
export default class YourCustomHandlerName {
    constructor(host) {
        this.host = host;
    }

    async generateChallenge(pssh, extra) {
        const { serverCert, sessionId, tab } = extra;
        
        // your challenge generation handler here
        // this.session = new SomeInternalHandler();
        // const challenge = await this.session.generateChallenge(pssh);
        
        return {
            sessionKey: sessionIdToUse, // Must be Widevine request ID for Widevine, extra.sessionId for PlayReady
            challenge: challengeB64 // base64-encoded challenge data to return
        };
    }

    async parseLicense(body) {
        // body: base64-encoded license data

        // your license parsing logic here
        // const keys = await this.session.parseLicense(body);

        const log = {
            type: "WIDEVINE", // or "PLAYREADY" or "CLEARKEY"
            pssh_data: "AAAAXHBzc2gAAAAA7e+LqXnWSs6jyCfc1R0h7QAAADwSEDAvgN1BHkiGvKW7H4AYoCQSEDAvgN1BHkiGvKW7H4AYoCQSEDAvgN1BHkiGvKW7H4AYoCRI88aJmwY=",
            keys: [{
                kid: "9eb4050de44b4802932e27d75083e266",
                k: "166634c675823c235a4a9446fad52e4d"
            }],
            timestamp: Math.floor(Date.now() / 1000),
        }

        return {
            pssh: log.pssh_data,
            log: log
        }
    }
}
```

* In `lib/customhandlers/main.js`, import your handler and put it into the `CustomHandlers` object.

```js
import YourCustomHandlerName from "./yourhandler.js"

export const CustomHandlers = {
    "hardcoded": { /* ... */ },
    "yourhandler": {
        "name": "Your Custom Handler's Name",
        "description": "Your Custom Handler's Description",
        "handler": YourCustomHandlerName, // the imported handler class
        "for": "WIDEVINE", // or "PLAYREADY", omit for both
        "disabled": false // true hides it from the list
    }
};