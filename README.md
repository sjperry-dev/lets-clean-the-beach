# Let's Clean the Beach

A team mixed reality game built in Unity for Meta Quest 3. I worked on the online leaderboard, scoring, ambient sound, music and effects. Other team members worked on the art, menus, interactions and gameplay, including the leaderboard artwork.

## A score that went negative for a frame

The score could briefly show a negative number. I moved the lower bound into the method that writes the score. Both rubbish and treasure updates go through that method, so a display reading the new value gets zero at minimum. The multiplier still applies before the limit.

One detail from the commit history is easy to miss. After merging, I had to put the collection sounds back in, then restore the clock tick separately. A clean merge wasn't enough to tell us whether the scene still sounded right.

## A bug in my leaderboard code

I wanted names to fit in seven characters. I took the first seven positions from the input, which works for a long name and throws on a short one. Even the empty fallback for a missing input field goes through that same operation.

I'd trim the input, reject blank names and only shorten names that exceed the limit. For a display limit I'd count text elements so a combining mark stays with its letter. I'd test a one-letter name, exactly seven, eight, blank input and a name with an accent. A failed submission should leave the score available to retry.

This is a retrospective based on the C# changes. The proposed fix hasn't been applied to the team build. The Unity project, third-party assets and service configuration remain private.
