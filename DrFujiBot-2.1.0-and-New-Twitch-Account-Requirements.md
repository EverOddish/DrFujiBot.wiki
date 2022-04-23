# Summary

As of DrFujiBot 2.1.0, you will need to provide your own Twitch account (your main account or an alt account) for the bot to use for all responses in Twitch chat. The DrFujiBot Twitch account will no longer be available in your Twitch chat.

# Explanation

Since the beginning of DrFujiBot 2.0.0 (released in 2019), the Twitch authorization token for the DrFujiBot Twitch account has been hiding in plain sight inside the DrFujiBot software. This means that anyone can take that token and impersonate DrFujiBot on Twitch, if they know how to find the token. If DrFujiBot is a moderator in a channel, this allows the impersonator to perform any moderator action in that channel, including banning other users.

This is obviously a security concern, but it was a conscious decision on my part, because I wanted to make DrFujiBot as easy to use as possible. It meant that users could have the DrFujiBot Twitch account answer commands in their Twitch chat without any other configuration needed. And it meant that I no longer needed to run a server for DrFujiBot (which is where the token was kept safely in DrFujiBot 1.0). My hope was that no one would go looking for the token, and that no one would abuse it.

In the past few weeks, a user contacted me and rightfully brought this security concern to my attention. I asked if they had seen any abuse, to which they replied no. I contacted a few streamers to let them know that having DrFujiBot as a moderator could present a risk, and took no further action. After some time passed, the original reporter of the problem wrote their own Twitch bot to impersonate DrFujiBot and demonstrated the risks in channels where DrFujiBot was a moderator by having their bot ban their main Twitch account. This caused several streamers to be concerned, some of which contacted me directly about the problem.

Now that the cat is out of the bag, I no longer believe that it's safe to leave DrFujiBot's Twitch token hidden inside the software. That is why I am now requiring that users of DrFujiBot provide their own Twitch account, and can no longer use the DrFujiBot account.