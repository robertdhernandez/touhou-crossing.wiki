# Dialogue

Dialogue is a critical portion of the game, therefore it is important to get accustomed to how it works. 

**IMPORTANT NOTE:** This is all conceptual at the moment. The improved dialogue system will follow how it is defined here, but the current system is very different. 

#### dialogue_create()

Creates a new dialogue node. Dialogue nodes have one or more pages of text. Once every page has been shown, responses are shown, which are child dialogue nodes. If a node contains no responses, it is considered a **leaf** and exits.

#### dialogue_destroy(node)

Destroys a dialogue node and frees it associated memory. Child nodes are freed as well, so it is only necessary to call this function on the root node.

#### dialogue_add_response(node, response, child_node)

Adds a response to the dialogue node. "response" is the string displayed to access the child node. 

#### dialogue_add_page(node, page)

### Dialogue Runner

The dialogue runner controls execution of a dialogue. 

#### dialogue_runner_create()

#### dialogue_runner_destroy(runner)

#### dialogue_runner_step(runner)

## Text Markup

Command | Tag | Description
--------|-----|-------------
**bold** | `[b]{text}[/b]` | Makes {text} bold.
**center** | `[center]{text}[/center]` | Makes {text} centered.
**color** | `[color=<code/name>]{text}[/color]` | Change {text} color, use # format such as #ff00ff or name.
**italics** | `[i]{text}[/i]` | Makes {text} italics.
**left** | `[left]{text}[/left]` | Makes {text} left-aligned.
**right** | `[right]{text}[/right]` | Makes {text} right-aligned.

### Built-In Color Names

List of valid color names for the [color=<name>] tag:

* aqua
* black
* blue
* fuchsia
* gray
* green
* lime
* maroon
* navy
* purple
* red
* silver
* teal
* white
* yellow
