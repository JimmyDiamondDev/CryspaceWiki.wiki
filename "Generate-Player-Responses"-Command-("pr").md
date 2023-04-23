The Generate Player Responses command is a useful command in that it drives how the story plays out. In most cases, it is recommended to pair this with the "dv" (define variable) and "neval" (nested evaluation) commands. This will allow you to make the character respond in such a a way that corresponds to the player's selected response.

**Overview**
The Generate Player Responses command is a pivotal part in creating branching paths, or simply, giving your character a more "life-like" appearance. It is most often combined with the "neval" command to accomplish this. There are four primary arguments that correspond with this command, that go as follows:
* The first argument is the index of the character that these responses should be shown for. If this is the player's character, it will be written as "mc" (only allowed in Scene View), otherwise, it will be written as a numeric index corresponding to the amount of characters in your story (including deleted characters).
* The second argument (which is separated by the "|" character) is the first response presented to the player.
* The third argument (which is separated by the "|" character) is the second response presented to the player.
* The fourth argument (which is separated by the "|" character) is the third response presented to the player.

When these responses are generated, they will be presented in a way identical to the above screenshot. Whichever option the player selects can be referenced by the "dv" (define variable) command and its "LAST_SELECTION" parameter) (will return 1, 2, or 3, depending on which response the player selects. This can then be referenced by the "neval" (nested evaluation) command to have the character respond in a certain way, or to have a set of actions take place depending on this response.

For example:
[c,1]This is a test script. Select 1,2, or 3 for various responses.

**[pr,1]This is the first option!|This is the second option!|This is the third option!**

[dv,playerSelectsOption,LAST_SELECTION]

[neval,playerSelectsOption]

[ncond,1]

[c,1]You selected the first option!

[ncond,2]

[c,2]You selected the second option!

[ncond,3]

[c,2]You selected the third option!

[endneval]

While you don't have to use, "dv", "neval", or "endneval" to run this command, it is recommended if you'd like the player responses to branch off into another section of dialogue or run its own unique events. In other words, you can run it independently, but this is only recommended if all three responses lead to the same result. Combining it with the aforementioned commands tends to be the most common and practical use.