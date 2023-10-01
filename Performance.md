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

# 3rd Part: Profiling 

We have ran a few JProfilers on our code to see what would happen. The work environment here was 1,300,000 million profiles as well as 300 decoy players on the server. The results are below.

![image](https://github.com/98ping/Alchemist/assets/67809373/0a5851fc-a7c9-4695-8013-d7b4181a6578)
![image](https://github.com/98ping/Alchemist/assets/67809373/96001c92-4634-48ac-b9d9-641499db237a)


# 4th Part: Feature Performance

This type of performance is related to some of our more server-intensive features. Such as grants, punishments, and alts. The processing for all of these values happens asynchronously and is sent to a cache that is updated through redis to ensure that there is never desync between servers. Doing this allows Alchemist to pull items in a faster time because our caches use HashMaps which have an O(1) time complexity. 

We also only call refreshes when they are actually required (such as when a player gets a new rank, gets a rank removed, or a rank gets deleted which then forces grants to be voided). This system allows Alchemist to be a lot less heavy when it comes to performance.
