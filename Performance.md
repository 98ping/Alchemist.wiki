# Performance Overview

For the Alchemist performance we can break it down into different parts:
* Join Performance
* Task Performance
* Feature Performance

# 1st Part: Join Performance

For this type of performance, Alchemist monitors how fast everything happens when a player joins the server. It is based on how fast the profile is looked up from mongo. If the profile isn't in mongo we create a new one.

![performance](https://github.com/98ping/Alchemist/assets/67809373/11e87576-3073-46a2-8ba5-973c0b3adebf)

This test was based off purely how fast it took to find and load the profile into the cache. 1,000,000+ entries showed a slight decrease in performance, but it was still very fast considering the conditions.

The things that we do in order after this has been dispatched go as following:
1. Update the player's current IP address
2. Update the player's username
3. Set player's current server
4. Make a new session and add it to the profile
5. Add UUID and username into the UUID cache
6. Save profile

# 2nd Part: Task Performance

This type of performance is subject to how we run tasks. The tasks that we run are not very impactful but could still be factored into the performance calculation.

We run 2 main tasks, `ClearOutExpirablesTask` and `SyncTask`. These tasks are pretty self-explanatory and are run using Bukkit's asynchronous schedular which means they do not appear on timings unless you factor in async-threads.
