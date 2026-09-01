# Introduction

Welcome to the Engine/FIS Electronics-Onboarding-2026 wiki! Reading this page is the correct place to start as a new Engine/FIS
Electronics member.

As a reminder, there is not one central electronics team for all of LRI. Rather, each technical team has its own subteam
for electronics. For information on pumps and airframe, see their respective channels in slack.

- Engine: Responsible for developing and testing the engine itself which will provide thrust to the rocket. This year,
  Engine Electronics is lead by Jacob Baumel, and will be working on:
    - cleaning up the wiring in the electronics box
    - improving failure recovery, and
    - increasing live data availability
- FIS: Responsible for designing a fluids system that can actually be flown in a rocket. This year, FIS Electronics is
  lead by Joseph Wang, and will be working on:
    - developing new sensors and driver code needed by the structures/fluids teams,
    - designing new hardware to facilitate integration with airframe.

# Onboarding Materials

We will be having in-person onboarding sessions which go over the content you need to know to effectively
participate in electronics work. These meetings will be on the following days:
 - 9/7: Software I 5-7pm Room TBD
 - 9/12: Hardware I 4-6pm Room Everitt 2310
 - 9/14: Software II 5-7pm Room TBD
 - 9/15: Hardware II 5-7pm Room Everitt 2310

However, due to the quantity of content, we unfortunately can't cover things like introductory programming at the
in-person sessions. Thus, we have this wiki you are reading to provide some information you can look at asynchronously
in the first few weeks of the semester, before the electronics onboarding starts proper.

For all experience levels, Harvard University's [CS50](https://cs50.harvard.edu/x/) is a great resource. It is a free,
online course that goes through programming fundamentals and is a great reference if you need it.

Depending on your technical background, we have a few different routes for you:

|                Experience Level                |                             Prerequisite Concepts                              | Recommended Resources                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|:----------------------------------------------:|:------------------------------------------------------------------------------:|:----------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                  Novice/None                   |                                     None!                                      | Harvard CS50, Weeks 0-5                                               | Even if you have never touched a coding language before, don't worry! We still have room for you! While we can't turn you into an elite hacker in a semester, we'll do our best to guide you through the beginnings of learning to code and try and provide projects that are at this skill level. To start, we recommend going through CS50, starting from week 0 up until week 5. This is a jumping off point, not necessarily the end-all be-all. However, it is a fantastic place to start. Unfortunately it will feel like taking yet another class, but there's only so much we can do about that. Once you feel comfortable with the content there, you can move on to the next level of onbaording concepts.                                                                                                                                |
| Beginner/High School/Language Other Than C/C++ |                   Variables, Conditionals, Loops, Functions                    | Harvard CS50 Weeks 1-5, Intro Project, Intermediate Info Wiki Section | If you have done some light programming, did programming for school like AP CS, or have some experience in another language (Java, Python, C#, Rust, etc.), we would still recommend taking a look at some of the CS50 content, to familiarize yourself with C syntax. Additionally, we have a curated introductory project (see below) that works you though a basic GUI program, and gives you the freedom and resources to customize it to your liking. At this level, you will likely be able to pick up on a lot of what we cover in the in-person sessions, but some of the details and syntax may be confusing and unfamiliar.                                                                                                                                                                                                               |
|       Intermediate/Some C/C++ Experience       |           Pointers and Memory Management, CS225/ECE220, Classes/OOP            | Intro Project, Advanced Info Wiki Section                             | If you have non-trivial programming experience in C/C++, then you are at a good point. This is the level we will be teaching from in our in-person sessions, so you should be good to go. If you want to brush up on your C/C++, then we still recommend checking out the intro project (see below) as a nice review, and even a chance to make something useful for yourself. If you're looking for even more, the Advanced section on this wiki contains some material that may help you get ahead of the curve, or just be interesting from a technical perspective.                                                                                                                                                                                                                                                                             |
|                    Advanced                    | Templates and Metaprogramming, Multithreading, Program Compilation and Linking | Intro Project, Advanced+ Wiki Section                                 | If you have significant C/C++ experience and are well versed in the base languages, you are ahead of the curve. You do still need to come to the in-person sessions. These sessions are not covering C/C++ or programming fundamentals but rather the connection between software and the hardware it runs on, computing models, and platform- and LRI-specific content. You may still want to check out the intro project too; some of the hard/extra hard/ultra hard challenges are fairly technical, and are a great exercise in advanced UI programming. If you are looking for some reading material, the Advanced+ section on this wiki has information about build systems and RTOSs that may interest you. NOTE: The content in this section is probably still under development as we have been prioritizing the more basic content first. |

# Introductory Project

As part of onboarding, we have put together a curated introductory project in C++ that is a good review over the content
you need to know. For more information, please visit [the repository page](https://github.com/liquid-rocketry-illinois/EF-Intro-2026).

# Environment Setup

In addition to programming knowledge, we also have made [this setup video](https://www.youtube.com/watch?v=5X7Kp0TJGMo)
which goes through the steps to install and set up the software environment you will need to work in LRI. Please make
sure you watch it and follow the install steps prior to attending the first in-person session. We will be starting the
day assuming you have done this and have a working environment. Please talk to a lead if you need help.