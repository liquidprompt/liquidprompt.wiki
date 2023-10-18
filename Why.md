
# TL;DR: Abstract

If you use the command line, you would most certainly benefit from using a good prompt system instead of the default one.
Among the seven most known prompt systems, some have a better design and some better supports certain features.

Our main conclusions are:

- If you are looking for the design providing the best overall user experience, you should probably use Liquid Prompt.
- If speed is of the utmost importance, you should bet on PowerLevel10k.
- If you are a devops juggling with containers, Starship seems to be the best option for you.

This article is in two main parts: the first one introducing the subject and presenting the main assessments,
and the second part going into details.


# A Prompt Systems Comparison

## What is a Prompt?

There are two kind of computer scientists: those who use the command line, and those who are retired.
Even developers who embrace highly integrated development interfaces have some kind of terminal available in one of their pane.
Like it or not, the shell is a core part of everyday life for most of the people expecting their computer to work for them.

Now, the shell actually have access to *a lot* of information about the computer.
And many of this information is about the current state of the work environment, which is of the highest interest for the user.
However, by default the shell only shows very few information if you do not ask specifically for it.
And the only location on the screen available for the permanent display of anything is the "prompt".

The prompt is this string of characters displayed right in front of the line where you type your commands.
In the most common default configuration, it displays only three information: the user, the hostname and the path —`user@hostname:path$ `.

But it may display more! And this is actually the objective of prompt systems.
Those "prompts" (to be short) actually add many information to this area of the command line.
For example, the most classical feature is to display the state of the Git repository the user is in.


## The Contestants

As is usual with software that target power users, the market is highly fragmented: there are a ton of available prompt systems.
A lot of people seem to enjoy programming their prompt from scratch and drop it on Github.

For the purpose of this article, I only considered 7 prompts, among the most popular, as per the number of fan articles seen by Google and as per stars on Github:

- [PowerLevel10k](https://github.com/romkatv/powerlevel10k), the most popular,
- [Starship](https://github.com/starship/starship), the one programmed in Rust, and [Spaceship](https://github.com/spaceship-prompt/spaceship-prompt), the original one (in the following, both are considered as one system, given their proximity, but you probably will use Starship, anyway),
- [Powerline](https://github.com/powerline/powerline), coming from status lines,
- [Pure](https://github.com/sindresorhus/pure), the surprisingly successful minimal one,
- [Oh-My-Posh](https://ohmyposh.dev), the portable one,
- [Liquid Prompt](https://github.com/nojhan/liquidprompt), the elder (historically the first to appear().

Note that the number of stars is not necessarily correlated with the age of the software.
For instance, Liquid Prompt first started in 2010, while Powerlevel10k started in 2014 and Starship in 2019.

*Disclaimer*: I am the original author of Liquid Prompt, and I will tend to explain here why I still think it is one of the bests prompts on the market.
All of those prompt systems are good quality free software, so I will focus here on the usefulness of their feature set, rather than digging into code quality or ease of installation & configuration.


## What You Need is Information Design

The rationale of a prompt system is that it is actually useful to have an immediate access to the current state of the system.
Seeing a *state change* right where the user actually looks is a very good *feedback* on their actions.
But of course this feedback should not come in the way of how the user works.

States should be chosen and displayed according to their importance for the user's work.
More precisely, a good prompt is a prompt which is:

- **focused**: it targets states that are actually useful to the user *during a work session*,
- **seamless**: it does not product friction with the user workflow,
- **scoped**: it targets states that can change by themselves or be changed by the user,
- **measured**: it embraces the fact that some states change less often than others (and thus it avoids being just a collection of states that only rarely change),
- **accentuated**: it makes more visible the feedback for more important state changes, while not polluting the visibility of stable/anecdotal states,
- **configurable**: be easy to immediately adapt the display of information, if needed.

To state it shortly, a good prompt system must be **well designed**.

My assessment of the overall design of the contestants is summarized in the following table:

| Prompt        | Focused | Seamless | Scoped | Measured | Accentuated | Configurable |
| ------------- | ------- | -------- | ------ | -------- | ----------- | ------------ |
| Liquid Prompt | 🌟🌟🌟  |  ⭐⭐    |  ⭐⭐  |  🌟🌟🌟  |  🌟🌟🌟     |  🌟🌟🌟      |
| PowerLevel10k | ⭐⭐    |  🌟🌟🌟  |  ⭐⭐  |  ⭐⭐    |  ⭐⭐       |  ⭐⭐        |
| Oh-My-Posh    | ⭐⭐    |  ⭐⭐    |  ⭐⭐  |  ⭐⭐    |  ☀️          |  ⭐⭐        |
| Pure          | ⭐⭐    |  ⭐⭐    |  ⭐⭐  |  ⭐⭐    |  ☀️          |  ⭐⭐        |
| *ship         | ☀️       |  ⭐⭐    |  ☀️     |  ☀️       |  ☀️          |  ⭐⭐        |
| Powerline     | ☀️       |  ⭐⭐    |  ☀️     |  ☀️       |  ☀️          |  ☀️           |

The "Design" section of the article (see below) goes into more details as for the *why*.


## Not All Features Are Born Equals

So what kind of features do our six contestants support?
One can consider six categories (here from the most important to the least important):

1. **shell essentials**: features usually found in a classic prompt (path, user, exit codes…), useful in everyday use (jobs, sensors, multiplexer integration…), or generally considered important (themes…).
2. **version control**: Git, Mercurial and co.
3. **environments**: dynamic configuration detection (virtual env, shell variables, containers…).
4. **toolsets versions**: current version of specific tools (programming languages, build chains, tools…).
5. **miscellaneous shell features**: shell-related features considered less important (network, terminal title, hyperlinks…).
6. **services**: services running permanently, online or on the machine (music, weather…).

Theses categories are delineated with the main use of the terminal in mind:

- Features in the *shell essentials* category is what you will need the most often, whatever you are doing in your terminal.
- If you are a programmer, you will pay additional attention to the *version control* and *environments* categories.
- If you are a devops, the *dev context* category is also of interest to you.
- If you do sysadmin, the *miscellaneous* category may contain some mildly interesting features.
- If you need features in the *services* category, you probably misunderstood what a *command line interface* is, or you are looking for a *status bar* (which a prompt system can be).

My assessment of the overall support of each feature sets is summarized in the following table:

| Prompt        | Essentials | Version control | Environments | Toolsets | Misc   | Services |
| ------------- | ---------- | --------------- | ------------ | -------- | ------ | -------- |
| Liquid Prompt | 🌟🌟🌟     | 🌟🌟🌟          | 🌟🌟🌟       | ☀️        | ⭐⭐   |          |
| *ship         | ⭐⭐       | ⭐⭐            | 🌟🌟🌟       | 🌟🌟🌟   | ☀️      |          |
| PowerLevel10k | ⭐⭐       | ☀️               | 🌟🌟🌟       | ⭐⭐     | ⭐⭐   | ☀️        |
| Oh-My-Posh    | ☀️          | ⭐⭐            | ☀️            | ⭐⭐     | ☀️      | ⭐⭐     |
| Powerline     | ☀️          | ☀️               | ☀️            |          | ⭐⭐   | 🌟🌟🌟   |
| Pure          | ☀️          | ☀️               |              |          |        |          |

The "Features" section below goes into details about how certain prompts supports some of those categories.


# Design

Each prompt system has an underlying culture, born from its history, that shows through its design.

For instance, Powerline had a huge impact on the adoption of extra characters in "patched" fonts.
Liquid Prompt targeted, right from the beginning, features close to the shell itself, along with having an emphasis on the design.
On an other side, PowerLevel10k was born for being as fast as possible.
Surprisingly, Starship also started with a promise of being fast, albeit it does not come close to PowerLevel10k (a good example of how languages are overestimated).
It does, however, gathered a large community, which in turn provided *tons* of toolsets support.
As a counter example, Pure started on the promise to be ascetic on the feature side, and sticked to the idea.


## If You Feel Sexy, You Look Sexy

As for the design, the canditate prompt systems can be spread in three categories:
1) those arguing that simpler is better (Pure and *ship),
2) those loving the classical "chevrons" look (Powerline and Oh-My-Posh),
3) those paying extra attention to the design (Liquid Prompt and PowerLevel10k).

The Pure team, for instance, makes a very clear statement that it is "pretty and minimal".
And by *pretty*, it means "comes with the perfect prompt character"i (sic) and uses pastel colors.
Its default look is pretty much obviously shared with Starship,
even if it allows for some theme configuration using the *chevrons look* as well.
In the documentation of this category of design,
not much is said as to why stuff is displayed (or not).

The second category follows more or less the same philosophy,
only thinking that *pretty* is to have a colored *background* instead of foreground,
the use of patched font for nicely separating *segments*,
and to use *icons* everywhere.

Of course, you will find prompt systems allowing
for a certain amount of configuration of either the icons or the colors,
allowing to reproduce one or the other style
(Starship and Oh-My-Posh both provide themes in both styles,
Liquid Prompt and PowerLevel10k have themes mimicking both of them).

The last category, however, goes into more details when it comes to the *why*
it shows things this or that way, and more generally allows for a more various set
of themes.

PowerLevel10k goes as far as providing a [configuration wizard](https://github.com/romkatv/powerlevel10k#configuration-wizard)
to build up the theme that you prefer, combining several design features
(number of lines, separator character, etc.)
However, out of this nice setup, the overall design approach is to display
whatever is to be displayed as flashy colored segments with icons.

Liquid Prompt provides out-of-the-box themes, but has the
[most diverse set](https://github.com/liquidprompt/liquidprompt/wiki/Themes#list-of-liquid-prompt-themes).
Some of its themes have no counterpart in the others, and change a lot from the
"series of segments" of all the other prompt systems.


TODO -- Example: tmux support.







## Focused: Essential Features are Essentials




## Seamless: It's About Time

Powerlevel10k is fast.
Starship is not faster than LP.


## Design Configurability


# Features


# Conclusion: Which Prompt for Which Use?


# To Usability and Beyond

About prompt servers.
