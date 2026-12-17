---
author: "Daniel Jackson"
title: "Bad situations"
date: "2026-12-16"
description: "A way to frame problems and find authentic demand"
ShowToc: true
TocOpen: true
hideMeta: false # removes date etc from post
summary: "A way to frame problems and find authentic demand"
editPost:
    URL: "https://forum.essenceofsoftware.com"
    Text: "Comments" # edit text
    appendFilePath: false # to append file path to Edit link
---
Over the last few years, I've explored a new way to think about problem solving, innovation and design. I call the approach "bad situations" (which you can abbreviate to BS if you like). I've used it in my consulting work to clarify what the actual problems are, and in my teaching to help students come up with more authentic software projects.

The idea is very simple in principle, although challenging to apply in practice (which is what makes it useful). Before you start working on solving a problem, devising a design, or creating some innovation, you ask yourself: what bad situation am I trying to fix?

## What is a bad situation?

To explain this, I'll need to tell you what "bad" and "situation" mean. Bad means first of all that some pain, inconvenience or annoyance is experienced. A problem worth solving must be bad enough to justify the effort: enough pain, for enough people, and occurring often enough. A situation is a state of affairs in a given moment or in a scenario (a series of related moments) in which the badness is experienced. 

An example: You open a bottle of wine for dinner and only drink half of it. The next day, you pour yourself a glass but the wine doesn't taste good any more. At that moment, you experience the bad situation, but the prior moment (in which you enjoyed drinking the wine the night before) is part of the bad situation too, because the badness arises only when you open a bottle one day and try to drink it a day later.

A bad situation usually has a root cause. In this case, it's that wine oxidizes when exposed to air. Addressing a bad situation involves understanding and mitigating the cause. In this case, you might decant your wine into a smaller container, freeze it, displace the air in the bottle with an inert gas or with glass beads, or vacuum pump the air out. Which mitigation works best will depend on details of the situation, and will usually create new bad situations. Vacuuming will flatten sparkling wine; glass beads are a nuisance to clean up; inert gases are expensive.

Some bad situations and their mitigations, like this one, are very specific. Others are more general. Untying and retying laces on sneakers is time consuming and hard for people with limited dexterity. Velcro closures fix that situation but many related situations too.

## Innovations fix bad situations

Every successful innovation is a fix for a particular bad situation. Take wine again: it is easy to see the bad situation a traditional corkscrew solves—you cannot drink the wine if you cannot get the cork out. But what about the Screwpull? Herbert Allen, in the 1970s, had the idea of coating a spiral wire with teflon, producing a thinner corkscrew that rotated smoothly into the bottle. Its bad situation? The awkward tugging required by conventional corkscrews—and the crumbled cork that often fell into your wine as a result.

Or consider the iPod. When it launched, there were at least six MP3 players on the market. So the bad situation cannot have been that music was hard to play, or that devices weren't portable. Rather it was that *you couldn't take your music with you*: all your music, that is. By combining fast transfer (with a Firewire port) and capacious storage (with the new Toshiba 5GB minidrive), the iPod let you upload your entire music collection.

## Bad situations that go unnoticed

Some bad situations are obvious, and remain unaddressed only until someone finds a mitigation. Prior to the discovery of streptomycin, nobody had any doubt that tuberculosis was a bad situation, or that its traditional mitigations such as fresh air and rest in a sanitorium were mostly ineffective.

But sometimes it takes insight (or good luck) to see a bad situation and the opportunity for an innovation. Others may fail to see it because they have become inured to it, or because they assume it's unfixable. When the microwave oven was invented, few home cooks thought it was bad to wait half an hour to heat up dinner.

A bad situation may get worse when circumstances change. When users of Skype wanted to include more than one person in a video call, they had to add each of them separately. This was not so bad for a family call with a handful of participants. But when covid-19 arrived, and university lecturers wanted to convene an online class with dozens or hundreds of students, this became intolerable. The innovation of the self-joining concept (in which participants join a call themselves through a previously shared link) propelled Zoom to dominance, and ended Skype's reign as the dominant video-calling platform.

## What a bad situation is not

To clarify how bad situations provide something new it might help to draw some distinctions with existing approaches. A bad situation is not:
- **A missing feature**. The perception that some desirable feature is missing from an application or system isn't a bad situation in itself, even if it might hint at one. More on this below, but in short this is the most dangerous mistake to make because it can blind you to real problems and tie you to foregone conclusions, eliminating opportunities for creative design.
- **A metric to improve**. We always want our technology to be faster, cheaper and more scalable. Poor performance can be a cause of a bad situation but is never bad in itself. A coding agent not responding quickly enough may become a bad situation only when it makes iterative work impossible.
- **A vague sentiment**. A perception that a situation is unsatisfying in some respect gives no objective grounds to find or evaluate potential solutions. You may be dissatisfied with recommendations from your music app, but a bad situation needs more clarity: for example, that obscure artists are inserted into the queue or that songs you don't like keep coming back.
- **A user story**. Some ways of describing situations, such as use cases and user stories, assume a "user" who faces some challenge. But many bad situations, like the Skype example, involve more than one user, and some aren't about the experiences of individual users at all. The bad situation of online polarization (produced by, amongst other things, algorithmic amplification of emotional content) is a problem for society as a whole.
- **A pain point**. A bad situation can't always be pinned to a single point in a scenario. Being overwhelmed by spam email isn't bad just at the moment that the email arrives; it's a continual annoyance that saps attention.
- **A job to be done**. A bad situation might be that something happens, not that something doesn't. The innovation of password authentication, for example, mitigates the bad situation that someone else might get access to your account.

Several of these contrasts are illustrated by a user story I came across recently in the specification of a password module (part of a demonstration of spec-driven LLM development). The story read: "As a new user, I want to create an account with username and password." But of course the new user wants nothing of the sort. They just want use the damn site. The bad situation that password authentication mitigates is that someone else might impersonate you and take the money in your bank account. No missing feature, no metric to improve, no user story, no pain point, no job to be done: just a disaster to avert.

Of course, password authentication mitigates other bad situations too: most commonly that the owner of the site wants to track its users. Authenticating has a single purpose—namely identifying a user—but a single purpose can mitigate more than one bad situation. 

## Why needs and wants don't help

On a visit to Y Combinator, according to a [post on X](https://x.com/sama/status/656892679817527296) by Sam Altman (its head at the time), Alan Kay graffitied a poster of YC's motto "Make something people want", replacing  "want" by "need." The motto reflected YC founder Paul Graham's conviction that too many startups were focused on making money rather than good products. Graham responded to Altman's post by noting that "making stuff people need but don't want kills startups."

The question of whether we should aim to satisfy short-term consumer demand or provide long-term societal value is important, and one for a designer to keep it in mind. Cory Doctorow argues that platforms connecting end users with business customers or creators (like social media, search engines, and app stores) inevitably get "enshittified" as the companies that build them seek to extract value at their customers' expense. 

In practice, however, most innovations fail because their intended customers *neither* want *nor* need them. The entire enterprise of "needfinding" rests on the dubious assumption that people have "needs" that can be elicited if only we can ask the right questions. Rolf Faste, in a [landmark paper](https://fastefoundation.org/publications/perceiving_needs.pdf) on needfinding, points to the contradiction at its heart:

> We speak of needs as though they exist in some real or physical way. We say “I need a car,” or “I need a house.” In actual fact, cars and houses are not needs in themselves, they are but one way to meet certain needs such as mobility or shelter. The need itself is a perceived lack, something that is missing. Needfinding is thus a paradoxical activity—what is sought is a circumstance where something is missing. In order to find and articulate a need, this missing thing must be seen and recognized by someone.

Needs are elusive, in other words, because they don't exist. Or at least they exist only in people's minds. As Merrick Furst and his colleagues explain in their book [The Heart of Innovation](http://theheartofinnovationbook.com), designers are often trapped in a "waking dream," imagining that they know who their customers are and what they want. They see people buying and using their product, but the real world is different, and when they make their dream product they discover that nobody wants it after all. The customers themselves are similarly deluded: they imagine they want or need something but when offered it they respond with indifference.

This happens not because people are stupid but because their thinking is skewed by cognitive bias. As Kathryn Schulz [explains](https://www.youtube.com/watch?v=QleRgTBMX88), being wrong feels like being right. There's no way to avoid this, Furst notes; the best we can do is to be aware of it, and to actively seek not confirmation but disconfirmation instead: to look for symptoms of indifference to our design ideas.

A bad situation is a better starting point than needs or wants because it exists, not in the mind's eye of the user or designer, but in the real world. It's concrete and irrefutable, and shifts the problem to the more tractable one of determining how bad the situation is.

## Solutionizing

A more basic flaw of needs and wants is that they are usually just proposals for solutions, bypassing the work of figuring out what problem is being solved. As I noted above, missing features, which are what users typically respond with when asked what they need, are especially unhelpful because they are meaningful only in the exact context of current solutions.

Before 2007, people told phone manufacturers that they wanted better keyboards. Instead of trying to build a better tiny keyboard, Apple removed the physical buttons altogether and replaced them with a multi-touch glass screen, showing a keyboard only when you needed to type. And nowadays most phone users don't type at all but dictate instead.

In class projects, students will often propose a "platform" to do something (say to manage job applications, or to allocate chores in a living group and track their completion). Such projects end up as hodgepodges of barely related features. The root cause is invariably that there was no compelling bad situation, and in its place just a vague sense that some particular functionality was needed. Why exactly it was needed was never clear.

## Bad situations correlate with product success

Are products more successful when they respond to a bad situation? Experience seems to support this claim. Innovations that are purely technology driven often fail. Remember the metaverse? Its promise of a life spent in a virtual social world inhabited by avatars seemed to be the very definition of a bad situation rather than an attempt to fix one.

As technologies mature, consumers become less influenced by core performance measures. Once digital sensors comfortably exceeded the resolution of film, camera reviews started to put more weight on ergonomics and more mundane factors like battery life. On the feature front, people care far less about sensors with higher megapixel counts and more about autofocus reliability, portability, image stabilization, and seamless workflow. In other words, bad situations sell cameras, not specs.

The story of the [Vacuvin wine pump](https://vacuvin.com/pages/our-story) is instructive. The very first version of the product was a runaway success because it offered an extremely effective and inexpensive fix to a bad situation. A refinement that offered a "clicking" feature that provides feedback telling you when you've pumped enough is present in all models. But some other innovations appear (at least from popularity ratings on Amazon) to have been less successful: a version with recycled plastic, one with a different handle shape, and one that combines pumping and pouring functions.  All of these offer some purported benefit but their bad situation is unclear.

![The Vacuvin product timeline](vacuvin-timeline.avif)

*The Vacuvin timeline, from [Vacuvin's website](https://vacuvin.com/pages/our-story)*

## Users must know bad situations

Understanding what bad situation motivated an innovation is often essential for using it effectively. When users mistakenly have a different bad situation in mind, they may be disappointed to find that situation unaddressed. Even if their situation was handled, it might not have been the primary one, and a simpler solution might have sufficed.

An example from photography: a novice might buy a telephoto lens hoping that it will make their subjects look closer. The bad situation they have in mind is that their distance from the subject is revealed by the photo, and they imagine that this impression will be eliminated if they put a longer lens on the camera. This is wrong: it's the perspective that's the giveaway. All a telephoto can do is magnify the image without changing visual relationships. As Robert Capa famously explained: if your photos aren't good enough, you're not close enough. Paradoxically, to make your photos feel closer you need a wider, shorter lens, not a longer one, because that allows you to retain a reasonable angle of view when you're right up against your subject. So what is the purpose of a telephoto lens? It is to reduce your angle of view, and include in your image less of the scene in front of you. You can do that with cropping too, but cropping loses detail. That loss of detail is the bad situation.

Some examples from computing: the Trash, first introduced by Apple in the early 1980s, was not (as some commentators explained at the time) an easier way to delete things. Its purpose was exactly the opposite: to *undelete* things. The bad situation was not that deleting was hard but that it was too easy, and if you deleted a file by mistake, you lost it for good.

Multi-factor authentication (MFA) mitigates a rather particular bad situation: that someone might attempt to access a system with your credentials without your participation. Many people have a vague sense that MFA makes logging in more secure, and they imagine that it might save you from being misled into logging in to a rogue site. Some forms of MFA indeed address this, by associating a domain name with a stored key and preventing it from being used on a different domain. But most do not, and that means that MFA will not save you from a classic "man-in-the-middle attack" in which you believe you're accessing your bank (for example) but you're actually accessing an attacker's site that is forwarding your requests to the bank. When the hacker attempts to access your bank account, and your bank sends an MFA code to your phone and you dutifully enter it in your browser, you are handing it to the hacker, not to the bank. In the more simple and common form of this attack, the attacker has established a conversation with you (through a fake security message, eg) and asks you to provide the MFA code to "prove your identity."

All browsers offer "incognito" or "private" browsing. These names alone suggest why users are often misled into imagining that this mitigates the bad situation of your browsing behavior being exposed to others. But it does nothing of the sort, and has no impact whatsoever on the visible of the requests that your browser makes. (In fact, many ISPs track your browsing history.) Secure connections (through TLS) help a bit, by hiding the request parameters of a request but not its domain. 

The bad situations that incognito browsing actually mitigates are rather limited. By preventing sharing of cookies with other tabs, it ensures that another user on the same machine cannot continue a session you started, and also that any cookies that were installed from your prior interactions that might divulge personal information are not sent along with your requests. To make browsing truly private, a concept like Apple's private relaying or a virtual private network is needed.

## Cascading bad situations

An innovation that mitigates one bad situation often causes another; design thus becomes a loop that converges when the remaining bad situations are tolerable.

Take backup, for example. Suppose for now that the bad situation is a hardware failure in which a storage device, such as a hard disk, suddenly stops working. Backing up your files mitigates this well: as soon as the disk crashes, you recover your files from the backup storage and you lose only updates that were made between the last backup and the crash.

For companies that provide cloud backup services, a new bad situation arises. A user can consume unlimited storage by repeatedly backing files up and then deleting them. A photographer, for example, could run a backup every time they upload a memory card, copy the best photos to a library, and delete the originals. To prevent this, companies either charge customers by the amount of storage they consume, or they purge deleted files, say after 60 days.

This now creates a new bad situation for the consumer. If a file is deleted accidentally, they may not notice it's gone until the file has been purged and it's too late to recover it. In fact, accidental deletion is a more likely cause of lost data than disk crashes, so makes a more compelling bad situation motivating backup. The new bad situation (of losing purged files) does not seem to have a good solution.

## Concepts and bad situations

Every concept is motivated by a purpose (see Chapter 5 in [my book](https://essenceofsoftware.com) for examples of purposes good and bad). Nowadays we often augment the concept purpose, splitting it into two parts: a positive value that it brings and the particular bad situation it mitigates. The bad situation helps shape the concept in a more intentional way. Here are three examples of how bad situations affect the design of a concept.

- **ElementStyling**. This is a concept that I've loved since I first learned about it, and whose subtleties I explored in one of [my earliest papers](https://dl.acm.org/doi/10.1145/226295.226322) on automatic design analysis. The purpose of the concept is consistent styling of elements within documents; the bad situation is that you want to change the styling of a large number of elements of a certain kind (for example, making section headers bold). The concept provides an elegant solution: you assign a style (such as "heading") to an element, and then any change to the formatting of that style updates all the associated elements. The bad situation motivates the need to retain the mapping from elements to styles, and to make styles mutable. As I explained in my [my book](https://essenceofsoftware.com), this is very different from the weaker concept in which a library of styles is maintained that can be *applied* (but not *assigned*) to elements, so that the element is updated with the style at that moment but without an ongoing association that would allow subsequent updates. This weaker concept addresses a less interesting bad situation: the tedium of initial formatting of elements.
- **CallForwarding**. Another example from my book, taken from [a paper by Pamela Zave](https://www.researchgate.net/publication/220702907_Secrets_of_Call_Forwarding_A_Specification_Case_Study). The question Zave posed was this: in the design of a call forwarding concept in a telephony system, should forwarding be transitive? That is, if line A is forwarded to line B, and line B to line C, should a call to A ring at B or at C? Zave noted that the answer depends on the bad situation. If these are land lines installed in offices, and the problem is that the occupant of an office might move temporarily to another office, then it should *not* be transitive (because if the occupant of office A moves to office B and the occupant of office B moves to office C, the new occupant of B will not want their calls forwarded). But if the bad situation is that someone goes on vacation and needs to delegate their work, then forwarding should be transitive, because the person to whom the work was delegated might delegate themselves.
- **AccessTokening**. The GitHub [web page](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for "personal access tokens" says they can be used "in place of a password when authenticating to GitHub in the command line or with the API." This is somewhat mystifying. An access token is a secret string just like a password, so it is equally vulnerable to someone sniffing it and replaying it, for example. In GitHub's documentation, the bad situation is never made explicit, but it is essential for understanding the concept. It's that a credential being used for an API, for example, might be compromised, and if the credential were a regular password, you'd need to change that password—a major annoyance if you've shared it with other services. The solution is to let the user create *multiple* tokens that can be separately revoked. This concept also provides a nice example of a positive purpose that can be articulated distinctly from the bad situation. Whereas a password lets you *authenticate* (prove that you are yourself), an access token lets you *delegate* (allow someone else to act on your behalf).

## Acknowledgments

A precursor of the bad situations idea was presented in a TedX talk I gave at MIT in December 2023 ([slides](https://people.csail.mit.edu/dnj/talks/tedx-23/tedx-23.pdf), [video](https://www.youtube.com/watch?v=LtvkRJuMa6A)) that told the stories of four successful innovations (the Web, the iPod, WhatsApp and Zoom) as design moves that replaced a bad scenario with a better one. 

This framing of innovation grew out of Michael Polanyi's notion of the operational principle—an archetypal scenario that explains how an invention work—which I'd learned from my father [Michael Jackson](https://www.researchgate.net/publication/225200873_The_Operational_Principle_and_Problem_Frames). I was also influenced by Christopher Alexander's argument in *Notes on the Synthesis of Form* that eliciting a complete set of requirements is impossible and that the best we can do is list the familiar, bad things that should not happen.

I broadened the scenario idea in a series of weekly conversations with Merrick Furst, whose book [The Heart of Innovation](http://theheartofinnovationbook.com) argues that authentic demand can be identified only with a deep understanding of the situation your customers find themselves in. Merrick's "situations" were richer and more psychological than my scenarios, and helped me see that a bad situation might not be reducible to one or even several points in a scenario.

I put the "bad situation" idea into practice in my consulting work with Oliver Goldman, a chief architect at Autodesk and author of [Effective Software Architecture: Building Better Software Faster](https://www.informit.com/store/effective-software-architecture-building-better-software-9780138249274) (an excellent source of practical advice on how to actually be a software architect). Oliver has infused concept design into the work of extending and integrating an exceptionally powerful—and often complex—suite of products, and working alongside him and his team has helped me clarify my approach. Jason Oliveira, in particular, connected bad situations to critical user journeys and used the idea insightfully. 

We use bad situations in our undergraduate software design class ([assignment](https://61040.github.io/fa26/assignments/e1/), [rubric](https://61040.github.io/fa26/rubrics/problem-framing/), [lecture](https://61040.github.io/fa26/lectures/how-to-innovate-no-builds.pdf)) to help our students find problems worth solving. The students and teaching staff, especially Eagon Meng and Carmel Schare, have contributed greatly to refining the idea.

In collaboration with Sam Paddock and his team at [Next Gen Learning](https://nxgl.ai), Eagon Meng and I have adapted bad situations for the design of AI agents. Eagon has shown me how to sharpen many concept designs with compelling bad situations, and is now developing a strategy to move more systematically from bad situations to concepts.

Herb Simon's much-quoted line from Sciences of the Artificial,

>Everyone designs who devises courses of action aimed at changing existing situations into preferred ones.

has been taken as his definition of design. A concept is precisely a "course of action" whose purpose is to mitigate a bad situation. Simon probably did not intend his formulation to be taken quite so literally, but it will serve well as our motto.


