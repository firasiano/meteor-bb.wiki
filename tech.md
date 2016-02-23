Meteor create whateverName
cd whateverName
Meteor 

Hot Push



meteor remove insecure
meteor remove autopublish

Meteor.publish("Chat", function () {
	return Chat.find();
});

Meteor.subscribe('Chat');


Chat = new Mongo.Collection("chat");


meteor add accounts-ui accounts-password
