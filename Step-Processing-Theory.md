# Preamble

## Guide Types
There are five guide types that are handled slightly differently
1. Achievements: Guides for getting Achievements
2. Dailies: Guides for Daily quests
3. Leveling: Guides for leveling through zones
4. Profession: Guides for advancing skills in professions
5. WorldEvents: Guides for various reoccurring events

### Achievement Guides
First, lets start by dissecting an achievement in World of Warcraft, like [Explore Argus](https://www.wowhead.com/achievement=12069/explore-argus).
It has an achievement id associated with it, 12069.  It may have a faction associated with it.  This one is neutral. It may have criteria, and this one has 13. Note that they are numbered by first walking across each row, before moving onto the next row.

Each step in the guide is likely to have an `|ACH|` tag. 

 
 
### Daily Guides
Daily guides are quest oriented, but the quests are expected to reset on a daily basis.  
Every quest in this guide type has an implicit `NOCACHE` tag, forcing the quest completed tests to never assume the quest remain completed once done.  They are structured much like leveling guides, but their repeatable nature usually results in reputation gain with some faction or gains in profession skills.


### Leveling Guides
Leveling guides are quest oriented, but unlike the `Daily Guides`, the quests are not repeatable and are oriented around some story line for a given zone.  They will usually have a set of lead-in quests from other zones or a quest from the Adventures Guide or the Warboard or some NPC that will direct you to the starting quest hub for the zone.  Quests in a zone generally fall into 4 categories:
1. Core Quests: Quests that you have to do in a fixed order to get to the final quest in the zone that usually has some juicy item as a reward.
2. Side Quests: Quests that are not essential to get the core quest line, but give you added experience points and gold and extra item rewards.  They can usually be completed at the same time as the core quests.
3. Zone Quests: Quests that just happen to available in the zone.
4. Hidden Quests:  Some quests in a zone are hidden or tracking quests.  Some kills of rares or looting of treasures are tracked by Blizzard using a hidden quest id so you can only the get special loot or whatever award only once.

Leveling guide quest also have a rank associated with them.  Ranks are:
1. The quests needed for the zone achievement.  For most zones this might be something like [Putting the Gore in Gorgrond](https://www.wowhead.com/achievement=8923/putting-the-gore-in-gorgrond).
2. The rest of the side quests not needed for #1.
3. The zone quests and all the zone rares and treasures.

### Profession Guides
These guides help you level up your professions.  There are two kinds of guides here.  One set of guides help you buy items for professions that can sometimes also be sold on the Auction House, i.e. purchase guides.  The rest of the guides tell you what to train for, what to buy and what to make to level up your profession skills.  If you decide to not follow the guide and make something else, that is just fine, the guide just adapts to your current skill level and makes the next recommendation.  Nearly every step in these guides are `M` or `N` steps with `P` tags.

### World Event Guides
These are special quest guides oriented around yearly (Midsummer) or monthly (Darkmoon Faire) events.


