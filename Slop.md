# My Thoughts on AI Slop Mods on the Workshop

Pre-2026 everyone worried about "AI quality", but quality issue are caused when the person using it doesn't test.

The real problem AI causes is QUANTITY of mods and QUANTITY of changes to mods.

## Why we get slop mods

The side effects of AI tools:

* It's faster to create things with lower effort.
* It lowers the barrier of entry so people can create things beyond their level of skill or comprehension.
* Because of the nature of RimWorld modding, it's easier to write code than it is to write tests.
* It's easier to keep adding more features.

Slop happens when a modder says "good enough" and ship something that "works for me".

Video game mods need a lot of in-game testing. People can use AI to create the mod but most of the testing has to be done manually.

Vibe coding without tests is a bad time on any platform/language because reading/debugging code is harder than writing code.

If you want to make mods see [mod process](https://github.com/oldmanwhistler/OMWRimworldModIdeas/blob/main/ModTools/Process.md) for stuff to consider.

## AI vs Quality

Some of my fav mods used AI for development. It is accepted that AI is useful as a coding tool. That doesn't mean we know best practices for how to use it.

The implicit problems with AI technology are:

1. AI makes it easier to publish with low effort and low skill.
2. AI exponentially increases the signal-to-noise problem in all content on all platforms.
3. AI can increase the rate-of-change of updates, which reduces stability, which causes no end of problems for users. (Why is VS Code updating 2-3 times a week?!)

These are what I think are the technology problems and I'm not including the problems that arise from the companies that are hyping AI, the "too big too fail" percentage of AI companies in stock markets, and the information used to train LLMs.

## Steam Workshop Always Updates

Steam workshop downloads mod updates all the time. [It now has a view of the latest updates you are subscribed to](https://steamcommunity.com/id/oldmanwhistler/myworkshopfiles?appid=294100&browsefilter=mysubscriptions&sortmethod=lastupdated) and if you have a big enough mod collection, you will notice daily updates.

It would be great if steam let you pause mod updates, but it doesn't. Furthermore steam has problems with pushing out mods that update multiple times a day. If a modder pushes out a stupid bug that breaks everything they are stuck waiting 24 hrs before they can push out fixes to people.

I haven't tried it yet, but Ferny has a [Localization mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3794747458) that allows you to "freeze" mods which should greatly increase stability on a modded playthrough.

## How I have a good time with mods in 2026

### Recommendation: Check for Newb Behaviour

There's a few things I look at that warn me to ignore a mod.

1. They don't have any in game screenshots. It is *really* easy to generate AI art, and if you at least see in game screenshots that means they've tested their mod in game.
   * Especially true for apparel. Generated AI apparel that isn't positioned to layer with other body parts.
2. They don't list their dependencies on Steam. This is a manual step that needs to be done after a mod is published and if they've skipped it then that shows a lack of process.
3. Mod size. I've seen a few of people mess up what they include in their mod (e.g. including the .git directory).

### Recommendation: Let Someone Else Do It

There are people doing an insane amount of effort creating and testing mod collections. The Progression discord shows an almost "full time job" level of dedication to creating and maintaining a free mod collection.

* [Ferny](https://steamcommunity.com/id/misterferny/myworkshopfiles/?section=collections&appid=294100) - professionally maintained collection
* [DanZinagri](https://steamcommunity.com/id/DanZinagri/myworkshopfiles/?section=collections&appid=294100) - they have their own collections and collections that are just tweaks to `Progression`
* [Samuel Streamer](https://steamcommunity.com/id/MrSamuelStreamer/myworkshopfiles/?section=collections&appid=294100) - collections created for their youtube series
* [veequeue](https://steamcommunity.com/id/veequeue1/myworkshopfiles/?section=collections&appid=294100) - collections created for their youtube series
* [MysteriousFawx](https://steamcommunity.com/id/mysteriousfawx/myworkshopfiles/?section=collections&appid=294100) - mod reviewer, may have moved on to something else
* [Regression](https://steamcommunity.com/sharedfiles/filedetails/?id=3734979613) - tweaked version of `Progression`
  
### Recommendation: Follow Mod Authors

If you like the mods someone makes then FOLLOW THEM ON STEAM. You get a special little section called "mods from authors you follow". This gives you a personally curated list of modders you like.

### Recommendation: RimWorld Workshop via Web Browser

I strongly recommend using the [Rimworld Workshop](https://steamcommunity.com/app/294100/workshop/) via web browser rather than inside of Steam. It makes opening tabs and `right-click to translate` so much easier.

### Recommendation: Sort by Updated not New

You'll miss out on new stuff, but it will ignore mods that have never been updated.

### Recommendation: Aging and Quality Indicators

When you find cool stuff on "latest updates", stick them in a workshop collection to bookmarked mods to try out.

* When you are going to start a new playthrough, go through your bookmark collection.
  * Check changelog. Is it updating too fast? Do a lot of the updates say "patching to work with $MOD" -- that could mean a bad architecture. Patches should only be required between mods that directly modify the same Vanilla behaviour. Is it not getting updated at all?
  * Check the comments. How does the modder respond to bugs?
  * Check the mod stats. How many subscriptions it has? How many collections it is in? These are quality indicators aren't there on when the mod is first uploaded.
* Does it have a github and an open source license? That is a potential sign of quality. If it has source code and a permissible license that means it can be maintained after the original modder moves o.
  * You can also look at the github history and get some indicator of how long the mod was under development before it was released, as well as seeing how active the author is in general.

This is why the RimWorld reddit doesn't allow AI assisted mods that are less than a month old.

### Recommendation: Dev Mode Quick Test

Run a short "dev quick test" with new mods to see that the mod does what it says before you add it to a playthrough.

Spawn all the things. Try on the apparel. Play with the mod settings.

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
