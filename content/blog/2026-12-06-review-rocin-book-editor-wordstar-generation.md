+++
title = "Review: Rocin, a book editor for the WordStar generation"
description = "A free and open-source book editor that joins myriad other book editors, but gets a welcome in these parts"
date = 2026-12-06
[taxonomies]
tags = ["markdown", "markdown editors", "writers", "writing", "free", "open source", "books", "Rocin", "WordStar"]
+++

{{ image(path="/img/rocin.webp", caption="Rocin’s interface takes me back to the days of WordStar, happy days") }}

An occasional post[^1],[^2],[^3] from *[The Markdown Handbook](https://md-handbook.com/)*.

Rocin, the book editor, takes me back to a time when we were kicking typewriters into touch – although many ended up in skips – and welcoming the computer into our lives. 

WordStar was the app that sprang to mind after installing Rocin and, indeed, WordStar is the app on which many of the commands are based. 

Of course, shortly afterward, we, as a company, switched to Macs and the graphical user interface (GUI), became the norm upon which most would come to rely on in their daily lives. The introduction of the GUI was at once a simplification, a time saver and a loss; a loss of control.

While the user interface made it so that everyone and most anyone could use a computer, the command line began to disappear for many. 

The graphical user interface took away the command line and replaced it with a screen packed with information, buttons and toggles. The command line was still there, lurking in such places as the Terminal on macOS, but it was a place many would never go, sadly. I became one of those people.

The user interface was what separated the tech staff from the chaff (the common people); the coders from the ‘users’. In other words, the tech staff and coders practised the dark arts.

WordStar would eventually become part of this UI circus before fading into the mists of time.

{{ image(path="/img/wordstar-interface.webp", caption="By <a href="http://www.warwickshire-ecosiht.org.uk/subject/ict/miscellaneous/user_interfaces.html"> Source</a> (copied from Wikipedia but the link is broken), <a href="https://en.wikipedia.org/wiki/Special:Redirect/page/37398368">Fair use</a>" }}

But Rocin brings the WordStar of old back to life, albeit tweaked, in an interface based on the command line.

It is easy to install using Homebrew (see the website for other methods):

```
	brew install ganymede-lab/tap/rocin
```

Once the installation is complete, type the following to bring up the demo:

```
	rocin --demo
```

Or begin with an empty novel by typing `rocin --new-project my-novel` (or `rocin -p my-novel`) into the Terminal.

Out of the box your files are stored in iCloud Drive (if available) in a folder called ‘Scribe’, so drafts can sync automatically across Macs. This also makes your books or notes visible to the likes of iA Writer and Vim. On a Mac with no iCloud Drive connection, Rocin uses `~/Rocin/` for storage or you can decide for yourself with `export ROCIN_DIR="$HOME/Rocin"`. 

There is no mouse required, although you can use it when switching between the editor, the file tree and the scratchpad (if open). All the ‘shortcut keys’ are there for you to navigate the interface and format your text.

There are four key combinations, or chords, to remember: ⌃K (block/file), ⌃Q (quick/nav), ⌃O (layout) and ⌃P (format). Once released, hit an additional letter to perform an action. So `Control-K` release `N` creates a new document, `Control-Q B` means move the focus to the binder, or file tree, `Control-O Y` opens the YAML strip, and `Control-P B` marks a word as bold format.

To bring up the scratchpad or focus on the scratch pad, type `Control-Q V`. This leaves you with the file tree in the ‘sidebar’ on the left, the editor in the middle of your screen and the scatchpad on the right. `Control-Q E` takes you back to the editor. While `Control-Q B` focuses on the file tree.

Rocin is a joy and a pleasure to use. But it reminds me of how much hard work it was to memorise all the key combinations. Something I was more adept at in my youth.

I’ll leave you to wander round the interface and get a hang of the key combinations. But Rocin has reserved its space on my Mac, because it brings back the past, in a good way. Who knows? I may even find the time to use it.

**Website**: [Rocin](https://ganymede-lab.github.io/rocin/#main-content)

*Haven’t found what you’re looking for? Try this site’s list of recommended [markdown editors](/markdown-editors/).*

***

**Small print**

[^1]: **Fonts**: Many screenshots on this site use a font in the editor called [iA Writer Mono](https://github.com/iaolo/iA-Fonts), made freely available by the company behind [iA Writer](https://ia.net), another markdown editor.
[^2]: **Development**: I am not a developer. So, I am not the developer of any of the apps mentioned above or elsewhere on this site. Nor am I earning a commission from any of the apps mentioned above or on this site. I wish I was a developer, because I would make the best markdown editor the world had ever seen. Probably.
[^3]: **Testing**: I use Macs to test out the apps, usually a 2022 MacBook Air (M2, Silicon); occasionally, a 2017 MacBook Air (Intel). Apps available for other operating systems are merely mentioned as a courtesy, and for the purposes of completeness.