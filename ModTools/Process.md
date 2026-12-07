# Tips for Making Mods

## Build for yourself

Build a mod that you are going to use in your playthroughs.

## Use mods

If you want to create mods, you first should start with using mods from the workshop. A lot of mods could be built using existing mods as dependencies to leverage their functionality.

Don't go from Vanilla + DLC to creating mods.

## Search the workshop

Got an idea? Does it exist already? What are you doing differently?

One of my biggest beefs with new modders are the ones who never frickin' search to see what else exists similar to their idea.

I've seen people use word-for-word the exact same name because they never searched for prior art. Have an answer when someone asks "what's different between your mod and the other mod I've been using for six months?"

Part of the problem is that Steam defaults the search results to "popular (one week)" which is asinine. Change it to "search relevance".

## Build a checklist for new mods

There's a lot of stuff you could forget when making a mod.

- GitHub repo
- README.md
- CHANGELOG.md
- LICENSE.md
- About/About.xml
- About/ModIcon.png
- About/Preview.png
- AI disclosure

## Ask AI for suggestions for mods to test for compatibility

After doing your own search, go to gemini (or something) and ask for what mods you should test for compatibility with your mod idea.

You'll probably have to request steam workshop links, and maybe hunt for the "continued" version of an old mod.

But it is still fairly good at suggestions for what mods to test with.

## Build tests

There are a couple of frameworks for testing RimWorld mods but at the very least you want to add "Debug actions" to easily create the scenarios that require specific testing.

## Player.log should have zero warnings

Don't make your users have to tell you about obvious problems.

## Play your mod in Developer Mod

When you are in developer mode the logging console will pop-up when an error happens.

## Sit on it before publishing

Don't publish the same day you did your last change. Add it to your existing playthrough and use it for at least an hour to see what else falls out from the changes.

The number of times I've been unable to play because someone pushed out a mod update. If you have published more than 6 updates to your mod in a month then you need to switch to having a developer version on github and a stable version on Steam.

## Steam Workshop Post Publish

You're not done after you've published your mod.

You still have to go to the Steam workshop and manually add all of the dependencies, add images and the README/description.

The first 300 words in the description are the most important because that is what people will see in search results.
