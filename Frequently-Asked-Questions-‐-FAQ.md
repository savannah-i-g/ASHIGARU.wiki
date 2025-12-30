# FAQ

Here will be a selection of what I personally feel would be Frequently Asked Questions. As the actual usage begins to build (hopefully), there will be more genuine queries I can add - & potential issues that need to be covered. I am currently using the issues system to track 'non-critical' bugs, or otherwise known problems, and that will be more likely to be up to date.

***

# Core

## Purpose

### Q:
_**"What is the Actual Purpose of this? What do I use it for? Why Did you Make it?"**_

### A:
The concept behind ASHIGARU was to create a unified TUI framework beyond just a single purpose - and to explore the utilisation of the CLI environment to the absolute extent of what it is capable of without modification to common & readily available Terminal Emulators. There are a lot of CLI only systems being designed, largely fueled by the growth & implementation of AI/LLMs - & as a result, there seems to be more and more solutions to unify how these ideas & projects work.

There's a sort of a situation where so many frameworks like this exist with beautiful TUI displays & interactive capabilities - but to access or use these features you still have to navigate using the terminal. Sometimes you end up with too many tabs (yes, I know tiling is a thing, I don't claim to have invented anything new here) or just want to have a ready TUI environment to have different things running at the same time. Ink came in handy here, and is the main thing keeping all of this held together functionally & visually - it also makes up a core of the advised Program Development practices.

## Implementation

### Q:
_**"The [X] Program isn't fully implemented"**_

### A:
If it is not fully implemented, and isn't a 'core' system function or program then it's because the program exists to implement development methods - if it is a core feature? Please submit an issue, it's likely a bug. For example, the 'sheets' program only works for a single row - it's a proof of concept to implement persistence & cell design.

It will likely be fully implemented in the future, and if not removed. In the case of the 'Suite' programs, these will be eventually published using the package installer/manager method via the [ASHIGARU Software Industries](https://github.com/Ashigaru-Software-Industries) organisation as a more complete selection of utilities.

## Input

### Q:
_**"Why can I not use my mouse?"**_

### A:
To clarify here, I'm hoping the idea would be that this type of potential issue or question might arise because the user has experience with other CLI based software that _**does**_ have support for 'cursor' or other mouse input. I am aware it exists, & I appreciate anyone who offers solutions or libraries that might support this - but I avoid it for a reason.

- Without a keyboard, your system is likely useless and I'd be interested to know how you managed to even get into ASHIGARU without being able to type. Not having a mouse in a terminal environment isn't abnormal, maybe just slightly odd in 2025.
- Click handlers are just annoying, I don't like them & as I've learned - neither does Opus 4.5. I'm sure Ink has a solution for this, but I have intentionally avoided it.
- Having the user become reactive with keyboard inputs can create a highly effective workflow when working with coding agents.

At one point, in a similar but older project, I had conceived the idea of using actual windows, to have these be draggable & resizable etc... this was incredibly naive. Tiling is the superior way, and in my honest opinion trying to extend a true desktop like environment would be gimmicky at best - at that point just use an actual Desktop UI/Environment.

## Performance

### Q:
_**"[X] about [Y] dependency being slow"**_

### A:
I honestly wasn't sure on how to word this one, but after submitting this to others I had got feedback prior to testing - this mostly revolves around performance or some other kind of issue relating to memory/CPU usage. Whether this is Node, js, React, Ink, or just using the CLI in general like this - I can assure you I know this works on hardware that most people should far surpass.

I test this system on a system running an Intel(R) Pentium(R) G3220T (Dual Core) CPU - this is accompanied by 8gb of DDR3 RAM & running Ubuntu 24.04.2 LTS with the default terminal. My test system basically encompasses the worst case hardware & most normie setup possible for a Linux environment. 

If you are using Windows, I can't help you.

***

# AI

## AI Integration

### Q:
_**"I don't want to use AI/I don't have API keys."**_

### A:
You don't have to, the majority of functions work otherwise - AI is only integrated into dedicated sections & best practices would have any programs use this as either a disabled default or to 'silently fail' without causing bugs & alert the user to the API issue.

## AI Usage

### Q:
_**"Did you use [Insert AI IDE]"**_

### A:
Yes.

If it isn't plainly obvious through usual telltale signs in the code, yes I did use a Coding Agent. This was created in coordination with my own custom systems that run using the Claude Agent SDK & Sonnet/Opus 4.5 - I also use Claude Code remotely, if needed. There are also significant elements I also edited & created myself (the large majority of UI features, for example, & the whole architectural concept/documentation) - and it is advised that if anybody collaborates or contributes, to include subtle/professional & appropriate comments to make it clear that you are not a coding agent.

At the same time, this covers the other point - if you contribute, yes it is highly probable that your contribution &/or work will have AI interact with it. I'm assuming whoever got as far as reading the GitHub page, documentation (& so on) to have realised that AI was likely used due to implementation - but I am including this section here to cover this.


