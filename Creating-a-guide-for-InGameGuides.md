Hello!

So you want to make a guide, fantastic news. Here is the place to find out how to make use of InGameGuides (IGG) interface and functionality.

First thing to understand, InGameGuides is an addon for World of Warcraft that simply takes data (or guides) and presents the user with a scrollable list of steps for them. The data comes from its own addon so you as the guide author can focus on writing the guide rather than worry about how to make your addon UI etc.

So what is this data?
Its a table (addons are written in Lua and tables are awesome). The table will contain all the data required to power your guide. this includes the steps required to take and any materials needed.
If your guide is for a profession (Tailoring/Engineering etc) you can make use of frame templates provided by IGG. For other guides or if you wanted to, you'd need to provide your own templates.
You can also provide some functions which can used to control how things look.