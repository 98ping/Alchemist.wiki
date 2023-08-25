# Performance Overview

For the Alchemist performance we can break it down into different parts:
* Join Performance
* Task Performance
* Feature Performance

# 1st Part: Join Performance

For this type of performance, Alchemist monitors how fast everything happens when a player joins the server. It is based on how fast the profile is looked up from mongo. If the profile isn't in mongo we create a new one.

![performance](https://github.com/98ping/Alchemist/assets/67809373/11e87576-3073-46a2-8ba5-973c0b3adebf)
