1. `meteor create newApp`

1. `cd newApp`

1. `meteor` 

1. Server/Client structure

1. `meteor remove insecure`

1. `meteor remove autopublish`

1. publish collection
`Meteor.publish("Chat", function () {`
	`return Chat.find();`
`});`

1. subscribe to collection
`Meteor.subscribe('Chat');`

1. create collection
`Chat = new Mongo.Collection("chat");`

1. Auth0
`meteor add accounts-ui accounts-password`
`{{> loginButtons}}`

