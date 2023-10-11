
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
- [Starship](https://github.com/starship/starship), the one programmed in Rust, and [Spaceship](https://github.com/spaceship-prompt/spaceship-prompt), the original one,
- [Powerline](https://github.com/powerline/powerline), coming from status lines,
- [Pure](https://github.com/sindresorhus/pure), the surprisingly successful minimal one,
- [Liquid Prompt](https://github.com/nojhan/liquidprompt), the elder.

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

My assessment of the overall design of the contestants is summarized in the following table,
while the rest of the article goes into more details as for the *why*:

| Prompt        | Focused | Seamless | Scoped | Measured | Accentuated | Configurable |
| ------------- | ------- | -------- | ------ | -------- | ----------- | ------------ |
| Liquid Prompt | ⭐⭐🌟  |  ⭐⭐    |  ⭐⭐  |  ⭐⭐🌟  |  ⭐⭐🌟     |  ⭐⭐🌟      |
| PowerLevel10k | ⭐⭐    |  ⭐⭐🌟  |  ⭐⭐  |  ⭐⭐    |  ⭐⭐       |  ⭐⭐        |
| Pure          | ⭐      |  ⭐⭐    |  ⭐⭐  |  ⭐⭐    |  ⭐         |  ⭐          |
| *ship         | ⭐      |  ⭐⭐    |  ⭐    |  ⭐      |  ⭐         |  ⭐⭐        |
| Powerline     | ⭐      |  ⭐⭐    |  ⭐    |  ⭐      |  ⭐         |  ⭐          |


## Focused: Essential Features are Essentials

So what kind of features do our six contestants support?
One can consider six categories (here from the most important to the least important):

1. classical shell essentials,
2. version control,
3. environments,
4. toolsets versions,
5. miscellaneous shell features,
6. services.


## Design Versatility


## Seamless: It's About Time


## Which Prompt for Which Use?

