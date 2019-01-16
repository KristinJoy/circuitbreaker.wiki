## Schemas (Front and Back End)
These are the [schemas](https://github.com/KristinJoy/circuitbreaker/tree/master/models) for back end. At the moment, there are only two schemas (MongoDB collections): Circuit and User. The front end has one more in the Game Provider - currentChallenge - but that is addressed below. Every time the front end uses the Game Provider to update the circuit, user, or both, the structure is reflected as follows:

For the [Circuit](https://github.com/KristinJoy/circuitbreaker/blob/master/models/circuit.js) Schema:

    {
      circuit_boundaries: [Number],
      challenges:[{
        object_gate: String, //word of object we want to confirm
        location_gate: {
          position: [Number], //array of lat/long coords
          name: String, //name of location
          address: String, //address in plain text
          category: String //whatever category the location belongs to
        },
        id_users_completed: [String], //ids of users that have completed this challenge
        full_challenge_text: String
      }]
    }
For the [User](https://github.com/KristinJoy/circuitbreaker/blob/master/models/user.js) schema:

    {
        username:String, 
        current_user_location: mongoose.Schema.Types.Point,
        user_session_boundary: {
          here_api_format: [Number]
        },
        current_circuit_id:String 
    }
## Game Context - Game Provider / Consumer
Our App takes advantage of [React's Context API](https://reactjs.org/docs/context.html) to inject state where we need it. In this case, we are injecting up-to-date information form the server wherever we need it in the App. The `<App/>` Component is wrapped in a `<GameProvider>` context that directly mimics the schema structure above after built in methods are called on it. Whenever you want to inject state, you can do so by wrapping Components in the <GameContext.Consumer> and accessing the correct (game) variable (for example game.user.username will give you the username as of the last update from the database).

The [Game Provider](https://github.com/KristinJoy/circuitbreaker/blob/master/src/Components/Contexts/GameContext.js) controls not only a larger 'state' of the game, but it also controls which 'screens' and 'views' are available to the user. There are methods inside the Game Provider to set these values:
#### updateUser(userId)
The `updateUser(userId)` method is called on the Game Provider to update the user information in the game. It takes a user ID as found in our Mongo Database as an argument and returns filled out user information represented as the user Schema above. User information can then be called via the (game) object:
`game.user.username or game.user.current_circuit_id etc.`
#### updateCircuit(userId)
The `updateCircuit(userId)` method is called on the Game Provider to update the user's current circuit information in the game. It takes a user ID as found in our Mongo Database and returns a matching circuit based on the user's `current_circuit_id`. If the user hasn't joined a circuit (their `current_circuit_id` isn't set) then this will return an error. Circuit information can then be called via the (game) object:
`game.circuit.challenges[0].object_gate //this is the word we are looking for in the current user's 1st challenge`
#### updateGame(userId)
The `updateGame(userId)` method is called on the Game Provider to update both the user and circuit information in the game. It takes a user ID as found in our Mongo Database and returns user information as represented by the user schema above and circuit information represented by the circuit above.
#### setScreen(screenName)
As the Game Provider also controls the screens and views, you can set the screen using the `.setScreen(screenName)` method. It takes the new screen name as a String and sets the screen in the Game Provider, which is then Consumed by the `<App>` component to [conditionally render](https://reactjs.org/docs/conditional-rendering.html) the chosen screen. It takes an argument 'screenName', which is the basic value in caps case (so `OpeningScreen`, `GameRoom`, `Challenges`, `CircuitReview`, etc.). The screen can then be switched via calling the (game) object:
`game.setScreen('OpeningScreen'); //can assign to an onClick or something`
#### updateGameAndSetScreen(userId, screenName)
Sometimes you will want to update the game before transitioning to a new screen, so the `.updateGameAndSetScreen(userId, screenName)` method takes care of that. It first updates the game, and in the server promise then sets the screen. The method takes the `userId` to update against and a new `screenName` to switch to, then updates the game then sets the screen.
`game.updateGameAndSetScreen('1edi234444dskjdsaa','CircuitReview');`
#### updateUserAndSetScreen(userId, screenName)
Sometimes you will not have circuit information but still want to transition screens with new user information (say, after the add user dialog), so the `.updateUserAndSetScreen(userId, screenName)` method takes care of that. It first updates the user information, and in the server promise sets the screen. The method takes the `userId` to update against and a new `screenName` to switch to, then updates the user and sets the screen.
`game.updateUserAndSetScreen('1edi234444dskjdsaa','CircuitReview');`
#### setView(viewName)
The `setView(viewName)` method is mostly used in the `<Challenges>` Component to switch between Camera and Challenge list views without having to change screens. It's a good way of keeping the current game data intact while gameplay is going on. The views are either empty or 'Camera'. The way the conditional `<Challenges>` renders is that any String other than 'Camera' will show Challenge list, and 'Camera' will show the Camera view. The view can be set via calling the method on the game object:
`game.setView('Camera');` or `game.setView(''); //if you want to go back to challenges view`
#### updateGameAndSetView(userId, viewName)
The `updateGameAndSetView(userId, viewName)` is a way to not change the view until the Game Object is updated. For some reason this is important to have, but I'm not sure why. I don't 100% see where it is used in our code, but it's good to have!
`game.updateGameAndSetView('1edi234444dskjdsaa','Camera');` or `game.updateGameAndSetView('1edi234444dskjdsaa',''); //if you want to go back to challenges view`
#### setCurrentChallenge(challenge, index)
`setCurrentChallenge(challenge, index)` is mostly used to transition to the 'Camera' screen, so it is called in the line before setView('Camera'):
    `game.setCurrentChallenge(this.props.value, this.props.order);
     game.setView('Camera');`
This allows the Camera view to operate on the correct Challenge in question. Because in the 'Challenges' view, we're displaying results by distance we can't use the usual indexing from the <ExpansionPanels>, so the original index needs to be passed as well. This is usually taken care of by the magic `this.props.order` in the code above. Anyway, this gives the information to the Camera view that is needed to be able to test the selfie/location against the right place.

## Routes
The [routes](https://github.com/KristinJoy/circuitbreaker/tree/master/routes) on the back end are accessed within the above `<GameProvider>` Component as well as at various onClick and life cycle functions within our React App's visual layer. The routes with their expected request and responses are detailed below:
#### addUser
[addUser](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/addUser.js) accepts a request body that contains a `username`, `latitude`, and `longitude`. The latitude and longitude are provided by the browser's geolocation, then after the user adds a username is sent to the route. It uses the latitude and longitude to set a boundary (Here API format) around the user that is then later used to search for Circuits that share that same boundary. The response consists of the added user's `userId`, which is then later used throughout the `<GameProvider>`'s methods above to update the User, Circuit, and Game object.
An example can be found in `DialogBox.js`
The request object would look something like this:
    `req = {
    username: 'New User!',
    latitude: 46.332323,
    longitude: -114.030403
    }`
> At this point it should be noted that these events can be chained in onClick() or life cycle functions. So for example, after a user clicks 'submit' on the add user dialog, the user is added to the server, React then updates the user information against the server information, then routes the user to the 'GameRoom' screen. Magic!
#### getCircuits
The [getCircuits](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/getCircuits.js) route accepts a request body that contains a `userId`. It searches the corresponding user for a boundary box in the Database, then searches Circuits for an active circuit that matches the user's boundary box. If found, it returns the correct circuit, if not it returns '404' (literally), along with a 404 HTTP header. If a 404 is returned, the `<GameRoomCard>` then moves on to the addCircuit route:
#### addCircuit
The [addCircuit](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/addCircuit.js) route accepts a request body that contains a `userId`. It searches the corresponding user for a boundary box, then creates a circuit with those boundaries and returns the circuit information. It takes a random array of objects and pairs that with the first 10 results from a Here API call to a random category to create random object_gate and location_gate challenges for a user in their boundary box. It saves the circuit to the database, then searchable and accessible by other users.
#### assignUserToCircuit
The [assingUserToCircuit](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/assignUserToCircuit.js) is accessed when a user 'joins' a circuit after the GameRoom screen. It assigns that circuit's id to the current_circuit_id of the user. It accepts a userId and a circuitId, so the request body would look like this:
`req = {userId: '34epskdfk3pkd4044', circuit_id: 'lkjladjdlkjslkaa'}`
it returns a 200 HTTP status code and the user's information 
> The User's information can be used to call the GameProvider updateGame() method at that point to reflect the new user session's game
#### update
The [update](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/update.js) route takes a userId and returns a user and circuit object that correspond to that userId and the current_circuit_id of that user. It accepts a request body that looks like `req = {userId: '12ljkflkj3iodsods'}` and returns a `res.user` to set the `<GameProvider>` user state and a `res.circuit` to set the `<GameProvider>` circuit state.
The update route is also located in the `<GameProvider>`'s `updateGame(userId)` method (as well as the `updateGameAndSetScreen(userId, screenName)` method) so it can be accessed through those (game) calls. Further, the updateUser(userId) and updateCircuit(userId) both access [`getUser`](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/getUser.js) and [`updateCircuit`](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/updateCircuit.js) accordingly.
#### submitChallenge
The [submitChallenge](https://github.com/KristinJoy/circuitbreaker/blob/master/routes/submitChallenge.js) route takes values from the `req` object created in the `Camera.js` component and returns boolean values corresponding to whether the user was in the correct location and whether the user image contains the required challenge object. The location data is passed into isWithinWindistance(), which utilizes a Haversine function to determine whether the user's submitted location is within a predefined radius of the challenge location. The image data (blob) from the request object is passed into getBinary() to convert it into a format that is acceptable to AWS Image Rekognition's detectLabels service. 

Sockets - Sending and Receiving EventsThe app employes a sockets layer, which is defined in `server.js` to handle the broadcasting of gameplay events to users within the same room. Specifically, these events are: a user joining a circuit, a user completing a challenge, and when a user has completed all challenges (i.e., when the game is over). 