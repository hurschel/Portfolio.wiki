Monday: No School

Tuesday: Absent

Wednesday: Absent

Thursday-Friday: When I came back, Sunil had made the AFK timer work almost perfectly. He had added a second screen that the program goes to when there has been no user activity. There were still a few problems that we needed to solve, though. One problem we had was that since we were using so much threading, the program was lagging. To fix this problem, we made it so that instead of checking whether the user was AFK constantly, we  would only check once every five seconds. Also, we also had to change the code so that the AFK timer would only trigger when no song was playing, since at the start, one song would begin to play even if a song had already begun. One last issue was that one of our variables wasn't being updated properly, and we were able to fix that too.