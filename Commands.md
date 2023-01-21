# Categories

Commands are separated into different categories. These are:

## General Chatting

* [hello](#hello)
* [image](#image)
* [echo, echodel](#echo-del)
* [truth-o-meter](#truth-o-meter)
* [love-o-meter](#love-o-meter)
* [yes-no-maybe](#yes-no-maybe)

## Math-focussed

* [roll](#roll)
* [flip](#flip)
* [randomword](#randomword)

## Social

* [hug, pat, kiss, boop, slap](#hug-pat-kiss-boop-slap)

## System / Bot

* [ping](#ping)
* [help](#help)
* [docs](#docs)
* [info](#info)

## Other

### Slash commands

* help (displays prefix and general usage information)

# Command Description

## Chatting

### hello

The bot greets you back.

### image

This lets you create a meme image, chosen from a template (List of templates: `image list`).

### echo(-del)

Echoes back what you said. `echodel` removes your message after sending its own.

### truth-o-meter

This command evaluates a truth-ness value, given a sentence. This is calculated based on the characters used in the statement.

### love-o-meter

Evaluates the love percentage between two given unique users. If only one user is provided, you will be the second person. This is calculated on the unique user IDs.

### yes-no-maybe

Responds randomly with "yes", "no" or "maybe" to a question.

## Math

### roll

Rolls a die or multiple dice. Specify the amount of throws and the die sides. Supports DnD notation (4d20).

#### Example

`roll 1 6`, `roll 10 6`, `roll 4 20`, `roll 4d20`, `roll 10d6`, `roll 1d6`

### flip

Flips a coin. Randomly decides between Heads and Tails.

### randomword

Picks a random word from a collection of words, chooses a random one and returns it.

#### Example

`randomword option1 option2 long_option_3 bread` -> Chooses between either "option1", "option2", "long_option_3" or "bread"

## Social

### hug pat kiss boop slap

All of these commands function the same. They send a random GIF performing the specified action towards a user you pinged.

#### Example

`hug @User1`, `slap @User2`

## System

### ping

Gets the current bot ping.

### help

Gets a list of all available commands.

### docs

Gives in-depth documentation about a certain command. This includes a description, usage, examples and more information.

#### Example

`docs help`, `docs docs`, `docs roll`

### info

Gets live information about the bot, such as compile time, upkeep time, links and more.