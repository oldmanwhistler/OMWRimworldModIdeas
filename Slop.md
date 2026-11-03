# My Thoughts on AI Slop Mods on the Workshop

## Why we get slop mods

The side effects of AI tools:

* It's faster to create things with lower effort.
* It lowers the barrier of entry so people can create things beyond their level of skill or comprehension.
* Because of the nature of RimWorld modding, it's easier to write code than it is to write tests.

Slop happens when a modder says "good enough" and ship something that shouldn't have seen the light of day.

Video game mods need a lot of in-game testing. People can use AI to create the mod but most of the testing has to be done manually.

Vibe coding without tests is a bad time on any platform/language because reading/debugging code is harder than writing code.

## AI vs Quality

If you are choosing to boycott AI then the existence of AI is enough for you to pass on things and that is fine. I hope Steam adds an AI disclosure flag to mods to make it easier for you.

As someone who falls more in the "I need to understand AI to keep my job and feed my family" camp, I think the big problems implicit with AI as just a technology are:

1. AI makes it easier to publish with low effort.
2. AI exponentially increases the signal-to-noise problem in all content on all platforms.
3. AI can increase the rate-of-change of updates, which reduces stability, which causes no end of problems for users. (Why is VS Code updating 2-3 times a week?!)

There are a ton of other problems that arise from the companies that are hyping AI, and the acquisition of the information used to train LLMs.

## Steam Workshop Mod Updates

Steam workshop downloads mod updates all the time. [It now has a view of the latest updates you are subscribed to](https://steamcommunity.com/id/oldmanwhistler/myworkshopfiles?appid=294100&browsefilter=mysubscriptions&sortmethod=lastupdated) and if you have a big enough mod collection, you will notice daily updates.

I haven't tried it yet, but Ferny has a [Localization mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3794747458) that allows you to "freeze" mods which should greatly increase stability on a modded playthrough.

Mod managers like RimSort and RimStack also have workflows where you can download mods outside of Steam.

It would be great if steam let you pause mod updates.

## How I have a good time with mods in 2026

### Solution: Let someone else do the work

There are people doing an insane amount of effort creating and testing mod collections. The Progression discord shows an almost "full time job" level of dedication to creating and maintaining a free mod collection.

* [Ferny](https://steamcommunity.com/id/misterferny/myworkshopfiles/?section=collections&appid=294100) - professionally maintained collection
* [DanZinagri](https://steamcommunity.com/id/DanZinagri/myworkshopfiles/?section=collections&appid=294100) - they have their own collections and collections that are just tweaks to `Progression`
* [Samuel Streamer](https://steamcommunity.com/id/MrSamuelStreamer/myworkshopfiles/?section=collections&appid=294100) - collections created for their youtube series
* [veequeue](https://steamcommunity.com/id/veequeue1/myworkshopfiles/?section=collections&appid=294100) - collections created for their youtube series
* [MysteriousFawx](https://steamcommunity.com/id/mysteriousfawx/myworkshopfiles/?section=collections&appid=294100) - mod reviewer, may have moved on to something else
* [Regression](https://steamcommunity.com/sharedfiles/filedetails/?id=3734979613) - tweaked version of `Progression`
  
### Solution: Follow Mod Authors

If you like the mods someone makes then FOLLOW THEM ON STEAM. You get a special little section called "mods from authors you follow". This gives you a personally curated list of modders you like.

### Solution: RimWorld Workshop via Web Browser

I strongly recommend using the [Rimworld Workshop](https://steamcommunity.com/app/294100/workshop/) via web browser rather than inside of Steam. It makes opening tabs and `right-click to translate` so much easier.

### Solution: Sort by Updated not New

You'll miss out on new stuff, but it will filter by mods that are getting active updates.

### Solution: Aging and Quality Indicators

When you find cool stuff on "latest updates", stick them in a workshop collection of bookmarked mods to try out.

* When you do look at them, check the comments for bugs, was the mod maintained, how many subscriptions it has, how many collections it is in. Quality indicators aren't there on when the mod is first uploaded.
* Run short test games with new mods to see what the mod does.
* Does it have a github and an open source license? That is a potential sign of quality. If it has source code and a permissible license that means it can be maintained after it is abandoned.
  * You can also look at the github history and get some indicator of how long the mod was under development before it was released, as well as seeing how active the author is in general.

This is why the RimWorld reddit doesn't allow AI assisted mods that are less than a month old.

## Recommendations for not bricking your save

### Recommendation: RimSort or RimStack

Use RimSort for organizing your mods. Not RimPy and not in-game mod sorters. In-game mod sorters required a load/change/reload loop which AT LEAST doubles the amount of time to try out a new mod.

* [RimSort](https://github.com/RimSort/RimSort) - python based, development started in 2023
* [RimStack](https://github.com/TheForgotten69/RimStack) - Rust based, development started in 2026

### Recommendation: mod lists

Use your mod manager's save/load mod list features when you want to try out something. Test new mods *outside* of your permanent games.

Pro-tip: stick the lists inside of a version control tool by using something like VS Code + git.

### Recommendation: auto-saves

 Keep a lot of autosaves so you can go back farther in time to before a mod issue happened. I use [RimSaves](https://steamcommunity.com/sharedfiles/filedetails/?id=1713367505).

### Recommendation: Pause Mod Updates

Pause mod updates either using `Localization` mod.
