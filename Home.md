
1) Why Meteor:
* Business
- Meteor offers a lot out of the box while working with other technologies in the ecosystem.

- Meteor is well funded, companies using it are increasing.
https://www.quora.com/Which-startups-use-Meteor-in-production

- Marc Andreeson: Meteor is what we should have built in 94 at Netscape.

- Community is huge.

* Engineering:
- Meteor is a Client, Server, Database Framework takes care of all plumbing for you and allow you to concentrate on developing business value.
- Changing data will result in DOM update immediately. No callbacks, no bindings, no controllers.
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

# How it works?
* User operates on a Single Thread
Every user operates on a single thread, CPU bound activities do block program execution, while I/O do not, this is through  asynchronous calls which is handled using event loops & event driven.
https://i.cloudup.com/VmluSV7rBp.png

* Deps computations are fast
Deps help building reactive user interfaces, Deps computation system is very efficient & it doesn't do poll and diff checks for changes. instead it is invalidated when a session variable changes.

* 1 Html for all our templates
Blaze parses our app.html and groups the content into head, body & templates, this task is handled by templating package.
Then it takes body with all templates & convert them into javascript file htmljs, this task is done by spacebars compiler --> app?template.app.js

Spacebars is Meteors' implementation of handlebars.

Blaze templates get converted to a javascript file, reactively between variable & templates happen through Observer pattern and Deps calculations.

Templates get converted into htmljs & components on the server side.

for example, Blaze.each will create an observerSequence. This will create an observer for the cursor, and use it to render the item in the DOM.
inserting a doc in collection will trigger an added notification for the observer.

Default DDP Connection:
client connects to server without telling it to do so. All configurable through DDP_DEFAULT_CONNECTION_URL.
All interactions with the DDP are managed inside the Connection class but you rarely need to use it because it's functions are attached to Meteor namespace ie: call, subscribe..

Latency Compensation:
Calling a 3rd party service  to get data cannot have latency compensation but storing the service response in a collection, gives us ability to do latency compensation.

How Latency Compensation works?
Before running the simulation, we start tracking changes for each DataStore, while running the simulation, we store original docs from local collection in a variable called serverDocuments then we update local collection Docs, after we receive the updated message from server, we update _server Documents and mirror that on Local Collection.

Cursor returned by Meteor method holds no data, it's just query representation. Same as DB cursor.

cursor methods are not reactive but we can observe changes for the cursor through:
_PollingMongoObserver
_OplogMongoObserver

var cursor = posts.find(~);
cursor.observeChanges({
   added: function(){},
   removed: function(){}...
   ...
})

How does ObserveChanges work:
* it creates a key from query & parameters.
* it creates multiplexer for that key.
* decide which driver to user (Oplog or Polling)
* Assign the multiplexer to the Driver.
* If there is existing multiplexer for the key then neither Driver not a multiplexer would be created.
* observeHandler will be created from callback assigned and added to the multiplexer.
* Multiplexer will send the updates to observeHandler.

What is Multiplexer:
Observing MongoDB is useful But it's not provided through Mongo.
Meteor implements this with taking CPU & Memory into consideration as it tries to reuse existing observers as possible.

Polling & Oplog Observer Drivers:

PollingDriver:
when an observer is created, it will look for any notification asking to poll for the collection the observer belongs to.

when a write operation happens, it send a poll notification. That notification will be received by any observer created for the collection so our observer will schedule a poll.
observer will block writefence until poll is done.

Polling will fetch all Documents that match the cursor. Then Observer compare the documents it received with the results from its previous poll, then send the changes to the multiplexer.

Meteor also has to call polling every 10 seconds in case any external methods caused changes.

OplogObserveDriver came to the rescue of this bad implementation and it's based on mongo's oplog.

it uses mongo's replica sets' oplog, it uses caching for cursor matching documents & buffering for cursor with limit.

