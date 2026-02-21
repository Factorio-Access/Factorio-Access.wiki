# Contributing to Factorio Access

Factorio Access is a volunteer-driven project and welcomes contributions. The best first step is always to get in touch on the [Discord server](https://discord.gg/CC4QA6KtzP).

## Non-Code Contributions

These are open to everyone and require no technical background.

- **Playtesting and feedback:** Testing the mod and sharing your experience is valuable, especially bug reports and feature discussions.
- **Helping other players:** Experienced players helping newcomers with questions on Discord is a meaningful contribution to the community.
- **Wiki contributions:** Wiki pages can be edited by any GitHub user who is logged in. If you spot something outdated or missing, feel free to improve it.
- **Compatible mod assessment:** Reviewing and testing other Factorio mods for compatibility with Factorio Access and reporting your findings helps grow the [[Compatible Other Mods]] list. See the section below for more about this.
- **Accessibility and UX expertise:** If you have a professional or academic background in accessibility or user experience, a structured review of the mod's design and feature decisions is genuinely valuable. Get in touch on Discord.
- **Word of mouth:** If you know someone personally who might benefit from or enjoy this project, telling them about it is a simple and appreciated contribution.

## Reviewing Other Mods for Compatibility

[write: 

1. use the mod portal page for the first assessment: 
- does it seem like it has a ton of features that would not use standard factorio classes? 
- does it have a non-standard new front end?
- does it have several required dependencies that would make it difficult to handle? 


2. review the lua code
- no control.lua at all is a good sign about no custom logic to adapt

3. play test in cheat mode. sight may be required for this

]

## Code Contributions

### Sought Work

The areas where code contributors are most needed right now are: 

- **Support for Space Age expansion features.** We have partial coverage here but we cannot officially support Space Age until we have substantially covered all key features of all planets. For some of these features we are waiting for API solutions and for others we need dedicated design and polish work. 
- **Support for compatibility with other mods.** Every mod is its own case but in general, more mods can be made more compatible. If a mod has custom logic, it might need custom accessibility logic. What is needed where becomes clearer as more people test more mods.
- **improving visualization features.** Visualization is valuable to for partially sighted players and sighted audiences of streaming mod players.  

If any of these topics align with your interests and skills, we would like to hear from you.

If you have ideas that are not covered in this list, please still do get in touch, but we would advise doing so before you start coding.

A few things worth knowing before diving in:

- **AI-assisted development is welcome.** The project itself is largely maintained with Claude Code, and contributors using AI tools are encouraged to do the same. That said, AI tends to be agreeable rather than critical — it is important to apply your own judgment and not take generated output at face value, especially on design questions.
- **Apart from the topics noted above, the likely answer to new features is no.** The mod is large, mature, and stable. Every addition needs to be taught, maintained, and can have wide consequences. The question is not just whether something works but whether it is the right thing to add, the best solution available, and something the team is willing to own long-term. Discussion before coding is strongly encouraged.
- **Visualization work has both benefits and risks**. Contributions are welcome, but the code needs to be non-invasive and straightforward to maintain. The project's maintainers are not always sighted, so visualization features cannot depend on sighted review to stay working.
- **Getting alignment early saves everyone time.** The `#coding-and-contributing` channel on Discord is the right place for that conversation. You do not need to have a finished implementation to start it.

The full contributing guidelines, including setup instructions, code standards, and a detailed framework for proposing new features, are on the main repository:

[CONTRIBUTING.md on GitHub](https://github.com/Factorio-Access/FactorioAccess/blob/main/CONTRIBUTING.md)
