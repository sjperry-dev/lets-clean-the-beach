# Let's Clean the Beach

[Watch the team's gameplay demo on YouTube · 3:06](https://youtu.be/ivRz4Eo246c)

We built a mixed reality game for the Meta Quest 3 at RMIT. You collect rubbish and treasure on a beach while the clock counts down. I worked on the scoring, online leaderboard, ambient sound, music and effects in Unity and C#. We shared the gameplay work. My teammates also made the models, animations, menus and leaderboard artwork.

The video shows the team build. This repository covers my part of it. The Unity project and assets are private.

## Fixing the negative score flicker

For a while you could see a negative score flicker on screen. I changed the C# code so that collecting rubbish and finding treasure both went through the same method to update the score. It applies the lower limit after the multiplier, so the display never has to correct a negative value from either of those updates.

I had to put the sound effects for rubbish and treasure back in after a merge. I restored the ticking clock separately. I'd check all three on the headset after merging changes to a scene.

## The seven-character limit

I wanted to limit names to seven characters. What I actually did was take the first seven characters of every name.

That works for a long name. Entering `Sam` would throw an exception before the score was submitted. The fallback for a missing input field was an empty string, which has the same problem.

I'd check for a blank name first and only shorten names that need it. I'd also check that the player can retry without losing their score.

The short-name fix hasn't been applied to the team build.
