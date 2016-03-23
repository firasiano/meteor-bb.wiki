
## 1) Why Meteor?
### Business
- Meteor offers a lot out of the box while working with other technologies in the ecosystem.

- Meteor is well funded, companies using it are increasing.
https://www.quora.com/Which-startups-use-Meteor-in-production

- Marc Andreeson: Meteor is what we should have built in 94 at Netscape.

- Community is huge.

### Engineering:
- UNIVERSAL JAVASCRIPT, Meteor is a Client, Server, Database Framework.
- RADICALLY LESS CODE, takes care of all plumbing for you and allow you to concentrate on developing business value.
- REACTIVE RENDERING, Changing data will result in DOM update immediately. No callbacks, no bindings, no controllers.
- Database apis work everywhere.
- Meteor works well with your RESTful Apis but you better use their DDP, (Sub/Pub) protocol.
The server side runs on top of NodeJs but eliminates callbacks hell.

2) easy to learn
* simple apis (simplicity = productivity)
* use mongoDB on both server/client.
* No crazy concepts like Angular.

3) Database
* Currently MongoDB, more is coming.
* Publish/subscribe architecture makes changes in 1 client propagates to all subscribed users.

4) View
* Supports Blaze, Angular, React.

5) Security
*Meteor includes Client vs Server and Code vs Data separation.

6) Tooling: 
There's no need for Gulp/Grunt or Bower

7) Testing: Velocity framework enables real time integration and unit testing with jasmine or Mocha syntax. Tasks rerun reactively when you save your code, and result is indicated by a green/red dot on top right corner.

8)Mobile support:
* Meteor + Cordova + Famous.
* Meteor mobile apps benefit from hot code push as well as web app.
Subsequent updates will be pushed by the meteor server to the app's local storage and the app will be reloaded.
No more resubmits to the app store and no more requiring users to update to the latest version.

9)
Ecosystem:
* Huge amount of packages with support for almost everything.
* Login system with Angular needs 100s of lines of code, with Meteor it is only 1 package, and place to add the login button.


Eliminate (Hell of Callbacks) with meteor, Fibers provide an abstraction layer for the event loop that allows us to execute functions in sequence 
https://i.cloudup.com/cO895VekjA.png

## How it works?
* User operates on a Single Thread
* Deps computations are fast
* 1 Htmljs file for all our templates
* inserting a doc in collection will trigger an added notification for the observer.
* Default DDP Connection:
client connects to server without telling it to do so. All configurable through DDP_DEFAULT_CONNECTION_URL.
All interactions with the DDP are managed inside the Connection class but you rarely need to use it because it's functions are attached to Meteor namespace ie: call, subscribe..
* Latency Compensation:
Calling a 3rd party service  to get data cannot have latency compensation but storing the service response in a collection, gives us ability to do latency compensation.