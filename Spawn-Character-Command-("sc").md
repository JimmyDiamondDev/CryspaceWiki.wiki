The Spawn Character command is unique, in that it should only be called prior to the "Fade In Game" command or after a "Pass Time" command, and never anywhere else. This command "spawns" a character in the Website View, and presents them as a "chattable" character. While you can technically call this command at any time, it tends to be more user-friendly to use the "Friend Request" command instead to spawn in a character if the "Fade In Game" command has already been called.

In essence, this command spawns in a character for the "Website View" and makes it so the player can interact with this character.

For example:

**[sc,0]** //The first character defined in a custom story is spawned in, and the player can see them (as well as their status) in the "Website View".

Using the "Friend Request" command tends to be more user-friendly if you're planning on calling this when the story has already started. If you're calling this prior to the "Fade In Game" command, or after a "Pass Time" command, that is the most appropriate use. It will spawn the character as chattable. This should be combined with the "Set Online Status" command, so the character can be marked as both "Online" or "Offline" in accordance to your story's needs. 

**This, or "Friend Request" is a necessary command to call before your character can chat in Website View. It is not necessary to call this if you intend on having your character only talk in "Scene View".**