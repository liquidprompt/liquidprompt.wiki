
# TL;DR: Abstract

If you use the command line, you would most certainly benefit from using a good prompt system instead of the default one.
Among the seven most known prompt systems, some have a better design and some better supports certain features.

Our main conclusions are:

- If you are looking for the design providing the best overall user experience, you should probably use Liquid Prompt.
- If speed is of the utmost importance, you should bet on PowerLevel10k.
- If you are a devops juggling with containers, Starship seems to be the best option for you.

This article is in two main parts: the first one introducing the subject and presenting the main assessments,
and the second part going into details.

*Disclaimer*: I am the original author of Liquid Prompt,
and I will tend to explain here why I still think it is one of the bests prompts on the market.
All of the compared prompt systems are good quality free software,
so I will focus here on the usefulness of their feature set,
rather than digging into code quality or ease of installation & configuration.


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
And by *pretty*, it means "comes with the perfect prompt character" (sic) and uses pastel colors.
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
However, out of the impressive technical capabilities,
the overall design approach is to display whatever is to be displayed
as flashy colored segments with icons.

Liquid Prompt provides out-of-the-box themes, but has the
[most diverse set](https://github.com/liquidprompt/liquidprompt/wiki/Themes#list-of-liquid-prompt-themes).
Some of its themes have no counterpart in the others, and change a lot from the
"series of segments" of all the other prompt systems.


## One Segment To Rule Them all

One interesting example of how the *design* approach matters
is how Powerline and Liquid Prompt show to the user that they are in a multiplexer session
(those are the only two having this feature).
Terminal multiplexers are those system allowing to have multiple permanent sessions
on a machine, and detach/attach them at will. Most reknown are screen and tmux.

Powerline will display a colored *segment* displaying the number of tmux clients attached to the session.
Liquid Prompt has split its support in two different informations:
it will first display the number of *detached* sessions,
and color the brackets enclosing the prompt core (user name, host, path)
if it is currently within a multiplexer session.
The visual clue is subtle, but if you think about it, it makes sense,
as it is "around" what changes with the connection.
There is no need to use a lot of space to constantly recall the user this information,
which should be quite stable during a work session.

Another example is how Starship and Liquid Prompt indicate when *sudo* is active.
Starship will display an icon (of a wizard),
while Liquid Prompt will change the color of the prompt mark,
close to where the user is typing comands, since *sudo* credentials
may dramatically impact their effect.

The same kind of difference occurs when connecting via *SSH*:
Starship displays yet another icon, aside from the hostname,
Liquid Prompt will display the hostname with its own color.
Both can show the hostname only if connected through SSH.
Oh-My-Posh shows a segment with an icon, and
PowerLevel10k will show both username and hostname under SSH,
but they do not show if the user have been switched locally, like the others.

The same approach goes for displaying writing rights or X support: Liquid Prompt
changes the color of an existing character, while other prompts tend to add a new segment/icon.

You probably starts to see the trend here: most of the prompts have been designed
with the idea that some atomic state must be added to the list of states, or not.
That is, they will tend to add a new segment (and/or icon) to the list of segments.
Liquid Prompt may very well be the only one that has given some thoughts to the idea
of maximizing the reuse of visual clues, and carefully locating them.

Essentially, most the prompts systems prioritize asking the question "did you know that?"
(e.g. "did you know that you have Python version 3.14?")
while Liquid Prompt prioritise telling "you should note that"
(e.g. "you should note that it's time to pull").


## Strength Lies in Diversity, not Similarity

Of course, a common claim among almost all prompt systems is that a lot of thing are *configurable*.
A user may reorder what is displayed, and completely change the look and feel of their prompt.
This shows in the diversity of the proposed themes.

Here, Oh-My-Posh has gone into a lot of efforts to advertise a very large set of themes.
Along with *ship prompts, they use a declarative configuration language that claims
to be the simplest way to assemble a new theme.

I see two problems around that idea, that seem to be very well spread among computer scientists,
even far out of prompt configuration (think of build systems, for instance):
1) the simplicity claim does not scale,
2) it induces too much constraints and restrain innovation.


### Simplicity Does Not Scale

The first problem is quite obvious if you try to interpret a fully charged prompt configuration,
for instance this random one from [Oh-My-Posh/atomicBit](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/atomicBit.omp.json):
```
<#ffffff>[</>{{ .HEAD }}{{ if .Staging.Changed }}<#00AA00> \u25cf {{ .Staging.String }}</>{{ end }}{{ if .Working.Changed }}<#D75F00> \u25cf {{ .Working.String }}</>{{ end }}<#ffffff>]-</>"
```
I am not kidding, I picked this one because it is actually simpler than
[the default one](https://ohmyposh.dev/docs/segments/git#sample-configuration).
What does it actually do? I am not sure I would really want to put any effort understanding that.
However, I can very well see the interest of doing the same as a Shell script, with commonly understood if/then statements,
instead of a brackets soup reverse Polish notation.

My guess is that, in Liquid Prompt, this would look like (not tested, just here for giving an idea):
```
    LP_COLOR_CHANGES=$GREEN
    LP_COLOR_COMMITS=$MAGENTA
    
    lp_git=""
    if _lp_vcs_head_status; then
        lp_git+="$lp_vcs_head_status"
    fi
    if _lp_vcs_unstaged_lines; then
        ret=$?
        if (( ret == 0 )); then
            lp_git+="$LP_COLOR_CHANGES ○+$lp_vcs_unstaged_i_lines/-$lp_vcs_unstaged_d_lines"
        elif (( ret == 1 )); then
            lp_git+="$LP_COLOR_CHANGES ○+0/-0"
        fi
    fi
    if _lp_vcs_commits_off_remote; then
        if [[ "$lp_vcs_commit_ahead" -ne "0" || "$lp_vcs_commit_behind" -ne "0" ]]; then
            lp_git+="$LP_COLOR_COMMITS ○+$lp_vcs_commit_ahead$NO_COL/$LP_COLOR_COMMITS_BEHIND-$lp_vcs_commit_behind$NO_COL"
        fi
    fi
```
Note also how the logic of displaying (or not) is decoupled from the coloring scheme.
Now, this may not seem *simpler* to you, but at least you can read it without having a headache,
and it seems to me that you can adapt it more easily to a larger set of use-cases,
and it has a finer granularity on the information it can display.

Now, just has it is a very hard problem to design good build systems
(which are a mix of declarative and imperative programs),
it is a very hard problem to design a prompt configuration system
(for the very same reasons).
So don't be too hard on the developers anyway, there is no silver bullet.


### Declaration Against Innovation

The second problem shows in the diversity of themes people can produce *in practice*.
The [list of themes available for Oh-My-Posh](https://ohmyposh.dev/docs/themes)
is impressive.
There is no doubt that the declarative approach motivates people to make themes.
However, when browsing the long list, it is pretty obvious that *they all look alike*.
Do not expect to have very different designs with those prompts,
it's all *lists of colored segments*.

Here, Liquid Prompt shows an interesting difference.
You can reconfigure themes with the classical `key=value` approach,
but more generally, themes are pure shell scripts arranging the available information.
This allows for all kind of subtleties, most generally displaying any information
in any form, for any combination of states,
which is completely impossible to do efficiently with a declarative approach.

Incidentally, the approach used by Liquid Prompt allows
to easily combine configurations (called *presets*).
So that you can use one theme, and then use a preset
to change some of its color (for instance if you have some colorblindness).

The impact of the approach shows in the
[diversity of themes that Liquid Prompt is proposing](https://github.com/liquidprompt/liquidprompt/wiki/Themes).
There, it's not just about changing colors and icons, but the whole user experience can be impacted.
For instance, the [GitCrux theme](https://github.com/nojhan/lp-gitcrux)
shows the default theme, but adds visual hints about what Git commands may be
useful given the state of the current repository.
For that theme, Liquid Prompt is more a data provider, a *theme engine* that it uses for its own purpose.

One can see some innovation in the [DotMatrix theme](https://github.com/nojhan/lp-dotmatrix),
where some information is displayed not with icons/segments, but just with some *directed spaces*.
For example, in Dotmatrix, when you are connected through SSH, a space surrounded with left
arrows is inserted between the terminal type (i.e. pure text or graphical session) and the user.
The same goes for indicating a multiplexer session: a space is shown between the user and the hostname.
The theme use the same idea for version control, and when some commits are waiting to be pushed
(spaced arrows to the left —where the server is)
or pulled (spaced arrows to the right —were you are).

This kind of design would necessitate a complete refactoring of the theme engine in other prompt systems,
but requires only a motivated developer knowing the shell on Liquid Prompt.


# Features

Design is good and all, but at the end of the day,
a software should have the features that matters.


## Essential Features are Essentials




## Seamless: It's About Time

Powerlevel10k is fast.
Starship is not faster than LP.


## Design Configurability


# Features


# Conclusion: Which Prompt for Which Use?


# To Usability and Beyond

About prompt servers.
