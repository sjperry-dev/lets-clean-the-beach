# Let's Clean the Beach

How much rubbish can you get off the beach before the tide takes it out to sea? We built this timed game in Unity and C# for the Meta Quest 3 as part of RMIT’s Mixed Reality course.

**[Watch the team play on Quest 3 · 3:06](https://youtu.be/ivRz4Eo246c)**

[![Rubbish scattered among the palms on the beach](https://github.com/user-attachments/assets/c61e0932-64c2-4eee-9b31-33a3820f430e)](https://youtu.be/ivRz4Eo246c)

## Playing a round

Use the left stick to move along the beach and the right trigger to switch tools. Crabs and seagulls compete with you for rubbish. You can keep clearing the shoreline or spend some of your remaining time looking for buried treasure.

![Bottles in the sand around a find](https://github.com/user-attachments/assets/503bee95-d163-495d-bcd0-dcf2ec4b1215)

The metal detector responds as you get closer to a find. Once you’ve narrowed it down, dig into the sand to uncover it.

![A gold ring exposed in a hole in the sand](https://github.com/user-attachments/assets/ac030774-89ae-45db-a4fd-6c657c70d94b)

## My part

I worked on the scoring, countdown, online leaderboard and sound. Rubbish and treasure are worth different amounts, but I used one C# method for both. It applies the multiplier, keeps the total at or above zero and then updates the display.

I made separate sounds for picking up rubbish and finding treasure. That way you can hear what you’ve collected while you’re still looking down at the sand. I also worked on the music, beach ambience and ticking clock.

![End of a round with 2675 points and the name entry field](https://github.com/user-attachments/assets/a1af1ce3-48e7-4ef5-b479-b4d4a962a5aa)

At the end of a round you can enter a name to submit your score or play again. I worked on the submission and leaderboard logic. A teammate made the leaderboard artwork.

We shared the gameplay and interaction work. My teammates also handled the models, animation, menus and playtesting. The footage is from our team build. The Unity project and assets remain private.
