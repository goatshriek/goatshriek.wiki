Hacktoberfest 2022 is officially over now. At the end of a big effort like this, I like to look back on the experience to see what went well and what didn't. Since I also like sharing these lessons and writing the occasional article, I'm immortalizing this here for all to see. I hope you come away with some helpful information, or at the very least enjoy reading it.

My Hacktoberfest journey is centered around [Stumpless](https://github.com/goatshriek/stumpless), a project I started as a learning experience for myself. As it grew I put a focus on making it accessible to newcomers to the Open Source community, and after several years it has started to become a fully featured library. Because it started as a learning tool for myself, I want it to be a positive learning opportunity for others too, and the involvement and contribution goals of Hacktoberfest align nicely with that goal.


## What makes this year different?
I haven't written about hacktoberfest in past years, despite participating. That's because Stumpless didn't see much impact from Hacktoberfest then. There were a few pull requests, sure, but hardly a noticeable difference in involvement.

This year was different. The amount of traffic listed on Github insights skyrocketed in October, suddenly averaging over 50 unique visitors a day for a project that previously was lucky to see 5 in a month. Most of it was listed as coming from github itself, ostensibly from the recommendations feature. Another top referrer was [up-for-grabs.net](https://up-for-grabs.net), somewhere I've posted the project and also a site linked to by the hacktoberfest site itself. That alignment of visibility probably contributed to the sudden influx of viewership.


## Have lots of "good first issues" ready
Copious amounts of issues that newcomers can work is important, of course, and the sudden rise in potential contributors meant this was even more critical. I thought I had more than enough issues ready, especially based on demand from previous years, but I found myself scrambling halfway through the month to refill the list. Fortunately I keep track of ideas for these in a Github project, so it wasn't too hard to get another round of them ready. But I was certainly being reactive, when I should have been more proactive and had them ready to go.

Usually this isn't an issue since the project doesn't see enough traffic for this to happen. I typically try to replace each closed one with a new one, either in the same vein or in a different area if there aren't any more like the original. But the newfound volume of interest meant this had to be accelerated a bit.


## Document all the things
I've put a lot of work into building out documentation for the project, and this certainly came in handy here. New issues and questions could be referred to the relevant page, and these had already been filled in based on questions from new contributors over the years. Most things were already documented, though a few gaps were found, such as a clear policy on whether pull requests with just "typo" fixes are accepted (they aren't).

But keep in mind that _having_ this documentation doesn't mean contributors will _read_ it. Several of the contributions had continuous integration (CI) failures because they either failed to read the quoted documentation, or didn't understand it. Despite the relevant portions of documentation being directly quoted and linked in issues, it still had to get caught either during CI runs or manual review in some cases. And more than one person tried to submit patches likely derived from some grammar checking tool.

It's understandable. Folks that are excited about getting some swag may be more inclined to just move quickly to a finished state, whatever the path to get there is. But it is a good reminder that their goal may not be a high quality commit in the end, but rather anything that will be accepted. If you want to maintain your own project's quality, you need to make sure you do that yourself.


## Continuous integration is crucial
The Github Actions that run for pull requests on the project turned out to be pretty effective at catching quality issues. I relied on them heavily to inform my reviews, and avoided spending time on full reviews until these were (at least mostly) passing.

Unfortunately the presence of these tests seemed to encourage some folks to use them as a testbed. They would push changes, see if it failed, and then either push more to test or just ask for help without going much farther on their own. A lot of this back and forth could have been avoided by just running the tests locally, especially when each workflow needs manual approval to run. If you're ever working on a project like this, do your best to test locally before pushing. You'll save yourself and the maintainers a lot of time, not to mention compute cycles from the CI runs themselves.


## Plenty of Weird
This is the internet; there's gonna be weird. But I hadn't seen much of it in my humble little corner with Stumpless before this, certainly not to this volume. Here are some highlights:
 * A number of issues and pull requests that made a nonsense change and didn't even bother to change the template text. Spam, plain and simple. I remember this being a gripe with Hacktoberfest in earlier years. Maintainers can mark these sorts of things as invalid/spam and have them not count, and if you get two spam markings then you're supposedly disqualified. So I am not sure why people would still do this? Were they counting on the maintainers not knowing to mark these as spam? Was there some other assignment they just wanted to generate stuff for, not caring what the result was? Shame on whoever assigned that! The pull requests themselves just added completely irrelevant files, in one case it just had the name of the project, another had HTML for a website of some sort.
 * Some dude allegedly in Yemen sent my maintainer mailbox multiple emails asking for $200 and providing his Western Union details. Technically I don't know that this was related to Hacktoberfest, but it came in at the same time as all this other stuff so I'm just lumping it in.
 * [This](https://github.com/goatshriek/stumpless/discussions/253) rather perplexing discussion topic. I'm not sure what the intent was behind this. Perhaps people just looking to talk? Maybe there was some assigment or something to open these things with no regards to quality. Or perhaps these are multiple accounts belonging to one person, which might explain the reply to a comment seemingly intended for someone else. Given that two of these users also submitted spammy PRs and comments elsewhere, this seems more likely to me. Bot accounts trying to build legitimate activity, maybe?
 * Comments on a few commits that don't seem to serve any kind of purpose, like [this one](https://github.com/goatshriek/stumpless/commit/f14c122a97d11a58d305a3da78a1e3a54e9b0866#comments) and [this one](https://github.com/goatshriek/stumpless/commit/d9091bcca75b889d3489f487a1b5a48fc6d4a1cd#comments). Again, what's the point?


## An overall success, but a time consuming one
Overall, there was a lot of new and legitimate activity on stumpless, which I consider one pillar of success in this whole thing. It gained 10 new contributors, and the star count grew by over 400%, for what that is worth. The project even gained localizations for four languages.

Of course there's the community benefit too, which is arguably much more important than the project itself. All of those newcomers made an open source contribution, many their first, albeit to a relatively inconsequential project. And if they got some merchandise form Digital Ocean or had a tree planted in their name, that's an added bonus I suppose.

But that success did come at a cost. I spent a LOT more time on the project this month than I normally do, and it wasn't all as rewarding as it typically is. For every two accepted contributions there was a spam/invalid pull request/issue, which took time that felt like it was wasted by all parties, mine and the submitters. I suppose finding a way to tally that waste against the good contributions might be meaningful to someone. But I've already spent enough time on this. Consider that an exercise for the reader.

To be fair, that extra load isn't _all_ bad. It exposed the need for automation in several validation routines, and provided a glimpse into the type of traffic the project might see if it became more popular. The spam was the only _pure_ waste of time.

And that time wasting will last well beyond October: I now have nine likely abandoned pull requests and claimed issues sitting around, and I'll have to wait for my staleness policy to expire before I can free them up. The blast radius is more than the month the fest is named after.

Hacktoberfest has been criticized for unintentionally encouraging spam requests from contributors just looking for swag. This was probably the loudest in 2020, when [#shitoberfest](https://twitter.com/shitoberfest) spawned to collect these criticisms. I did see some of this kind of activity this year, but supposedly marking it as spam would go towards disqualifying them from the reward. I can't speak to whether that is _actually_ how it worked, but it did at least give a small sense of consolation that I'd hopefully made it more difficult for the people who wasted my time to get their trinkets. For my part, I simply rejected changes of this nature and moved on. But I also am not seeing the volume of this garbage that others are, so I wouldn't consider my experience representative for the larger community.

In fact, it's easy for me to imagine that a larger project would suffer more than Stumpless. They likely aren't having trouble getting exposure, and are instead spending the majority of their time on features and bug fixes. Their documentation is already developed and robust, with fewer holes to be exposed by inquisitive newcomers. The extra time needed to maintain a list of issues with enough direction for a newcomer to pick them up easily and fend off questions and spam probably wouldn't make sense for a project like that.

I would do this again, absolutely. But my advice to others considering it from a maintainer side is to be ready for the extra load, rushed contributors, and spam. And if you're one of those people that started something for it and then got busy, lost interest, or whatever the case may be, do the maintainer a favor and let them know you're done. Don't be afraid: it will save them and others time in the end, and they'll appreciate that.
