# Warning: This wiki is currently outdated.

The wiki was written for mod versions up to 0.15 which cover Factorio version 1. The base game is now at version 2, which is different in a few ways. Similarly, Mod version 0.16 for Factorio 2.0 has significant differences.

# Wiki intro

Welcome to the Factorio Access wiki! This wiki is being written by the mod developers to introduce the game in the context of the mod. Like the mod, the wiki is a work in progress but we aim to include pages for everything supported in the game. 

This wiki home page offers an overview about the game, the mod, and the wiki. You can navigate between wiki entries by jumping between headings on the pages, and you can navigate between pages using the links on page or from the contents table on the right hand sidebar. The first twelve wiki chapters are written in the order of encountering their topics in the game, while later chapters are a little more mixed because the game progression becomes less linear and we have been adding new pages as we bring support to new features our of order.

The online version of this wiki has the latest information, but we also periodically make offline copies. [Offline copies of this wiki can be downloaded here.](https://drive.google.com/drive/folders/1zq2arBICbTcvoQ94gRSYig5_lwgvpq6f?usp=sharing).

# Factorio intro

Factorio is a game where you build your own factory piece by piece. You assume the role of an engineer whose spaceship has crash-landed onto an alien planet. There are various natural resources like ores, trees, rocks, and lakes around you. In addition, sometimes you can find dispersed communities of large alien ground insects collectively known as the “biters”.

Your ultimate goal is to build yourself a new rocket so that you can leave the planet. However, your engineering database is missing the technology available for building a rocket. In fact, you have hardly any technologies available to you at all! Therefore, you will first have to set up some self-sufficient research labs and unlock all the technologies you need, while you gather and process the material resources you need for that.

The good news is that you are a very skilled engineer who can craft a lot of things quickly by hand, and you also know enough basic crafting recipes to get your first few machines up and running. The first thing you will need to do is to mine some resources by hand and start smelting up some metal ores. You also set up coal-burning machines that you can use to acquire more coal in a self-sufficient way. Later you build your first electric power system, which will support your first research labs. As you do research, you will unlock new technologies that will help you branch out your production abilities, with technologies such as conveyor belts, train systems, oil refineries, and flying robots.

Factorio is played from essentially a top-down perspective on a mostly flat, two dimensional world that can be divided into square tiles such that everything can be referenced using coordinates or compass directions. When the enemies are in peaceful mode or are turned off, you can play the game at your own pace, and gradually you put together sprawling machine systems that do tons of cool things autonomously. The game has very good sound design, but it also has a lot of features that rely on vision, which is where the Factorio Access mod comes in.

More info about the game can be found on **this wiki**, or the game's [official website](https://www.factorio.com/) or [official wiki](https://wiki.factorio.com/).

# Factorio Access intro
Factorio Access is a free and open source modification that reads the world and behavior inside Factorio so that it can be played without needing vision. The mod is an unofficial Factorio project by volunteers. It is written in Lua, and using the official Factorio modding API, which allows us to access most of the game elements with ease. The mod follows a philosophy of keeping the original experience of the game as much as possible, and so the focus primarily is to give information that would usually be provided visually, while you do the building and planning as usual. The mod also has some unique features, but they are meant to be alternatives to the vanilla features that are dependent on vision. You can read more about these in the [Unique Features page](https://github.com/Factorio-Access/Factorio-Access/wiki/Factorio-Access-Unique-Features).

The mod also strives to support a good multiplayer experience, and it is being designed to be versatile so that players with different levels of vision can enjoy playing together seamlessly. 

The mod was started by Crimso in the summer of 2022. The original repository has development on pause, while the "beta" repository managed by SirFendi has ongoing development since the summer of 2023.

# Mod accessibility overview
Last updated September 8th, 2024

As of the Beta release of version 0.14.0, the mod offers a streamlined singleplayer experience. It is now in the phase where most features of the game are deeply accessible, while every major system is at least surface level accessible. As always, there is room for improvement, and we focus on revising weaker features while also coming up with new unique features tailored to player needs:
* All basic gameplay features are extensively supported. Examples: navigation, crafting, building, and research.
* Most features work the same way they do in Vanilla Factorio while the mod simply assists by providing contextual information.
* Some features are unique to the mod, as alternatives to vision-based interfaces. Examples: Scanner tool, audio rulers. For more info about this, check the [Unique Features page](https://github.com/Factorio-Access/Factorio-Access/wiki/Factorio-Access-Unique-Features).
* Some features are now well-supported but there is room for improvement. Examples: Driving, electricity management, circuit networks.
* Some features are partially supported but they need more work: Multiplayer mode, alert messages. 
* We still need to add support for some auxiliary features such as achievements, translations, and gameplay preferences.
* Compatibility with other Factorio mods is a secondary goal, because mods can be considered as a major aspect of the full Factorio experience. Many mods require additional work to make compatible and accessible, but the requirements list can be long or short. We have started a list of compatible mods, ([find the list here](https://github.com/Factorio-Access/Factorio-Access/wiki/Compatible-Other-Mods)).


# Mod development overview

Overall, updates are released a bit irregularly because the development team is a handful of volunteers contributing in our free time. We work in parallel on improving the existing features, adding new features, and fixing bugs. Our todo lists are managed using the GitHub issues system, and we choose what to prioritize based on player feedback and discussions on the [Factorio Access Discord server](https://discord.gg/Uw7BdZ8bFR). Feedback and questions are always welcome!


# Information sources overview
In game, you can get description information about most items and entities by selecting them with the cursor and pressing "Y" (by default). In addition, the default save games list includes demo maps that show various systems in action.

For information about how to install the mod and a summary of the keyboard controls, check out the [readme page](https://github.com/LevFendi/Factorio-Access). To learn about updates and changes, read the [changelog](https://github.com/LevFendi/Factorio-Access/blob/main/CHANGES.md).

For information about the game itself and mod features, this wiki is a source written specifically for players without sight. As an alternate information source, you can use the [official Factorio wiki](https://wiki.factorio.com/). For live help and discussion, you can join us on the [Factorio Access Discord server](https://discord.gg/CC4QA6KtzP) to ask questions or join discussions. Furthermore, Factorio's official forums, official discord server, and official subreddit are all good places for discussing the game. 

The online version of this wiki has the latest information, but we also periodically make offline copies. [Offline copies of this wiki can be downloaded here.](https://drive.google.com/drive/folders/1zq2arBICbTcvoQ94gRSYig5_lwgvpq6f?usp=sharing).

# Wiki chapters overview

Chapters 1 and 2 introduce the basics of the game such as how inventories work, controls, how progress in the game is measured, what resources exist, and how to gather them. Chapters 3 to 6 cover the machines and systems of the very early game known as the "burner era". Chapter 7 introduces electric power and Chapter 8 explains research and technology, which is the main form of progression in the game. Chapters 9 to 12 cover the tools and concepts of automation, which lie at the heart of the game. Chapters 13 and onward cover later systems and concepts that get unlocked as technology progresses. Note that these later chapters are in the order of when features get introduced to the mod rather than order of technology progression. Therefore you might want to check out the later chapters out of order.

In addition, we have some non-chapter pages that cover other information about the mod, such as our recommended map called Conpass Valley, or pages that discuss early game milestones, example maps, and unique features of the mod.

# Non-chapter wiki pages
Many wiki pages are not in the chapter system. They include things like the launcher, demo maps, info for contributors, a tutorial transcript, and more. These pages can be found in the navigation sidebar with the numbering of "A1". "A2" and so on.

# [Start main chapters: Chapter 1: Gameplay basics](https://github.com/Factorio-Access/Factorio-Access/wiki/Chapter-1-%E2%80%90-Gameplay-basics)
