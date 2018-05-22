# Building the Messaging Service

**ng g service messaging**

The messaging service will obtain the user’s permission to send push notifications and listen for any incoming messages.

1. ### Get Permission from the User
getPermission() - All browsers/devices will ask for the user’s explicit permission to receive push messages from an app. After the user confirms, Firebase will return a token that we can reference to start sending messages.

2. ### Save FCM Token in Firebase
updateToken() - Whenever you send messages to a user you must reference this token, so we are going to save it in the firebase database database. This token can change for a variety of reasons, such as clearing the browser cache, so we need to update

3. ### Listen for for Messages
receiveMessage() - Now we just need to listen for new messages on the frontend. When a new message is received, it will push it’s value to the BehaviorSubject so we can treat it as an Obserable.

1. ### When the app is active
When the app is active, we want to display messages in the app itself. It would be distracting to get push notifications while you’re actively working in an app. I’m going to do this in the app component, but you could add this to your own component designed specifically for managing push notification preferences.

`export class AppComponent implements OnInit {`

  `message;`

  `constructor(private msgService: MessagingService) {}`

  `ngOnInit() {`
    `this.msgService.getPermission()`
    `this.msgService.receiveMessage()`
    `this.message = this.msgService.currentMessage`
  `}`

`}`

**In the HTML, you can simply unwrap the BehaviorSubject with the async pipe.**
`{{ message | async | json }}`