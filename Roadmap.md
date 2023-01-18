# Updated Roadmap for SCSMUSH Development (Jan 2023)

SCSMUSH's first plot arc is concluding this month and, now that the combat system is online, its second will feature the Cosmos Cup, a worldwide fighting tournament. This will be an opportunity for friends new to SCSMUSH (and potentially other MUSHers from the broader community who apply to join and seem cool) to join and try out the features we've been developing.

By _April 2023_, in anticipation of this (at least temporarily) increased user base, my main goals are an expansion of autologger features, a scene scheduler or calendar, a new version of bboards made in Django and integrated with the previous two features, and some new combat features. I'll separate the combat features into their own category and begin by discussing the first three goals collectively.

## Overview: The Purpose of Bulletin Boards

By default, chat roleplay is ephemeral. Unless you copy and paste and save it to text, when you close the chat, it disappears. This can be disappointing if you like going back and re-reading your good times. But it can also be an obstacle to maintaining a running storyline: unlike in a tabletop game like D&D, MUSHers may or may not be present for any given scene, whether for OOC reasons (scheduling) or IC (character shouldn't be there). Even if a character doesn't ICly know what is happening without them there, a player might OOCly want to for various reasons (like, the scene might plausibly have some repercussion relevant to their character). So, players have various ways of communicating OOCly to facilitate roleplaying. These typically are:

* OOC chat, communicated to the same room, not stored.
* Game-wide chat "channels," like "Public," which are stored but typically used for in-the-moment purposes like announcing that a scene is starting or just shooting the shit with other people logged in.
* Paging, a private message to anyone (or multiple people) currently logged in.
* Mailing, a private message to anyone (or multiple people) that is stored and, if a player is not logged in when they receive it, they are pinged with a notification about unread messages once they do log in. This is basically in-game email.
* Bulletin boards, for public announcements that are stored and allow players to subscribe to specific boards with different topics (like, the doings of a specific in-game faction their character might belong to), meaning that if they log in with unread posts on said boards, they are pinged with a notification.

Because of the public and stored nature of bulletin boards, they are the mode of communication most suited for 1) announcing an upcoming scene that you want anyone subscribed to a board to know about and be able to attend and 2) posting a "cutscene," a little snippet of RP with your character doing something between scenes. But as you might imagine, this involves some drawbacks:

* For announcing scenes, although characters are pinged when they have unread posts, they might read the post and then forget; the game does not know when the scene is scheduled for, as that's just text in a post, and does not ping people again like a proper calendar would.
* For cutscenes, this content is separated from the logs where the rest of the RP is stored. When going back years later to read a plot, the cutscenes do not appear in the list of logs. Players can get around this by compiling board points into "artificial" logs and posting them to the site by finessing the autologger, but board posts relevant to a plot (which could include staff announcements, too) are not integrated into the list of logs.

What's important to keep in mind is the habits of MUSHers, as I understand them: old hands are used to logging into the client and finding what they're looking for, typically by getting pinged with unread mails or posts or looking to see who is where doing what, and only going to a website for specific archived information like logs. Those habits may not be universal anymore, since Ares, the Ruby-based alternative to Evennia, is more closely integrated with its website (e.g., allows combined play-by-post and in-client posing). But I think most of my pals are used to operating this way. So if we just put information like "upcoming scenes" in a widget on the homepage, they might not see it, because they'll log in using a downloaded MUSHing client instead of using the web client.

If my understanding of my fellow MUSHers is correct, then what we want are features that ping characters in-client about RP relevant to them (upcoming scheduled scenes, posts on boards they are subscribed to, mails) and that display archived information coherently on the website.

## Posts

Thinking this way, I think what we want is 1) a Django model for a "post" that can include announcements and cutscenes, which can be tagged as relevant to a plot and then displayed in the website archive in chronological order along with logs, and 2) to develop the Scenes model so that they can be scheduled for the future, described in advance, and ping players in-game (along with a homepage widget for Upcoming Scenes just in case).

Unlike Scenes, posts only ever have one "participant," in the sense of the author or person posting. But some posts are effectively one-person "logs" in terms of their relevance for RP (announcements containing background information relevant to a plot and cutscenes) and some are not (staff announcements about updates to the game, scheduled scenes that may or may not actually happen and shouldn't show up among logs if they don't, posts only relevant to a specific faction). So we can think of a post as information that is stored, available to everyone subscribed to the "board" of which it is a subset (which is sometimes everyone, like for staff announcements), and notifying those to whom it is available when unread. We could then have posts of specific "boards" (like Plot Information and Cutscenes) be displayed on the website in the log archive integrated with the list of scenes, and tag posts and scenes alike with relevance to specific categories (like plot arcs) so they'd all display together.

This does imply that there is a kind of "tagging" that applies to both Scenes and Posts as I've described them, at least to mark them as "related to the same plot." Maybe that's a flaw with this proposal to distinguish these two models. But I'll pause these general thoughts here and note the specific features instead.

## Notes After Chatting With Eugene: Poses and Posts

Upon reflection, I compared the wrong things: posts are like _poses_, and "boards" are like scenes. Poses and posts have a single author and are a subset of a larger set that is "relevant" to specific groups of people. For scenes, the group of people is in the "room" in the game, and for boards, the group is the subscribers. But in theory, we could make poses more like posts, e.g., if you go to a room with an ongoing scene, the game could offer to show you all the "unread poses" that you missed (so you don't even have to look at the log on the website to see what's happened), much like one would expect to be pinged by a board to which they're subscribed. Posts have subject lines and poses do not, but other than that, conceptually, they're chunks of information with an author relevant to some self-selecting group.

So as Eugene just said: "once we build an 'alerter' for one system, we could just use it for the other." What's missing is some sort of "asynchronous alert" that's needed for bulletin board posts and a way to designate yourself a relevant party, e.g., subscribe to a board, much as you would move to a room on game to observe a scene live and watch the poses scroll by.

## Non-Combat To-Do

* Player editing of logs
* Sorting of logs on website
* Categorization/tagging of logs as, e.g., relevant to a specific plot
* Cutscenes integrated with logs on website
* "Plot notes": display of some overview of the plot thus far on the website separate from the logs
* Scene scheduling
* Something that looks like @bb to people in-client, however it actually works
* If time: "scene availability," basically, individual calendars so players can try to schedule with each other, like a MUSH Calendly or something (which I don't think exists and I think is a neat idea, but which no one would expect us to have and for which I have no proof of concept)

## Combat To-Do

* Multitargeting
* Ability to "cancel" an attack if you didn't mean to do it
* Ability to "transfer" an attack to someone else (e.g., you all OOCly agree that one character can cover another)
* Healing that depreciates depending on how much someone has been healed
* More effects (persisting buffs attached to heals, persisting debuffs)
* "Bossmode" to multiply LF and interact with action counter when implemented
* "Minions" to spawn character bits from templates and give them combat commands
* "Parties" to designate characters as on the same side in a given fight
* "Time Limits" to track number of actions and decide, based on the comparative LF of the Parties, what the result is at the end of the time limit (win/loss/draw)
* If time: "Challenges"/MMO-Style Checks for characters in bossmode to impose on parties, like "do X damage this round or you all take damage" or "designate a defender and make sure they survive this next attack or you all take damage" (see my chatter in the combat_design channel on Discord)
* Something I want to think about: advancement, or leveling up. Just some notes: on the one hand, new players get into that sort of thing, and it can facilitate people hopping on to do a little RP. On the other hand, it's not something the main characters will care about, and it's something that's more fun for us to just pace out however we like rather than requiring ourselves to do X amount of RP, or whatever. I'm thinking about some sort of "horizontal advancement" system where you don't necessarily gain stats but you can gain the capacity to "equip" stuff, and then what you equip can be doled out at whatever pace. So, e.g., we might decide "hey, it doesn't matter how much you RPed, in X scene you picked up Y item so now it's yours -- but! You only have so much Capacity, so you can't equip it alongside a bunch of other stuff" -- something like that, that balances rewarding progressive build-up of XP with just handing out buffs whenever we like.

# [Archive] Proposed Roadmap for Future SCSMUSH Development (Mar 25, 2022)

## Scenes V2
Complete Daniel Otero's unparalleled genius plan for scenes, logs, announcements, and the calendar.

## Refactor Bulletin Boards
Arx's @bb code is wack. Let's take what we've learned from Scenes V2 and put all that shit in a database table.

## Combat System
Let's d-d-d-d-d-(interrupted by Shining Moon)

## Attempt Upgrade to Evennia 1.0 on Test Server
It would be nice if our development were relevant broadly to the open source project. But 1.0 is new and no doubt stuff will break.

## Modularize our Code into a "MUSH Package" contrib for Evennia 1.0
Let a thousand MUSHes bloom.