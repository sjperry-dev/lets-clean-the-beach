# Let's Clean the Beach

We built Let's Clean the Beach in Unity for the Meta Quest 3 at RMIT. I worked on the ambient sound, music, effects, scoring and online leaderboard. I shared the gameplay work with the team. Other members also handled the art, animation, menus and interactions, including the leaderboard artwork.

## Fixing the negative score flicker

For a while you could see a negative score flicker on screen. I changed the C# code so that collecting rubbish and finding treasure both went through the same method to update the score. It applies the lower limit after the multiplier, so the display never has to correct a negative value from either of those updates.

I had to put the sound effects for rubbish and treasure back in after a merge. I restored the ticking clock separately. I'd check all three on the headset after merging changes to a scene.

## The seven-character limit

I wanted to limit names to seven characters. What I actually did was take the first seven characters of every name.

That works for a long name. Entering `Sam` would throw an exception before the score was submitted. The fallback for a missing input field was an empty string, which has the same problem.

I'd check for a blank name first and only shorten names that need it. I'd also check that the player can retry without losing their score.

This is a write-up of my part of the game. The Unity project and assets are private, and the name fix hasn't been applied to the team build.
