The Friend Request command is very similar to the Spawn Character ("sc") command, with one minor difference - the player must confirm the addition of the specific character to their friends list.

Example:

* [fr,0] //This command sends the player a "friend request" for the first character referenced in the custom story.

It is highly advisable that this command is called as opposed to the "Spawn Character" command once the "Fade In" command has been completed, and you're not passing time using the "Pass Time" command. Please note that this command halts execution of other commands until the friend request has been accepted.

This command is intended to create a more intuitive experience so that random characters do not show on the player's "Friend List" without them consenting to it. They must first accept the friend request before any further execution takes place. Once the player accepts the request (which they will get a notification for), your custom story will continue executing. From there, this character will be treated like any other character spawned in by the "Spawn Character" command, and you can begin calling the "Send Chat Message" command with this character referenced, or any other command you wish to use.

It is recommended to pair this with the "Set Online Status" command, so that they appear online immediately after accepting the request.