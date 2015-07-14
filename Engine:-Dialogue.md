# Dialogue

Dialogue is a critical portion of the game, therefore it is important to get accustomed to how it works. 

## GameMaker Functions

#### dialogue_create()

Creates a new dialogue node. Dialogue nodes have one or more pages of text. Once every page has been shown, responses are shown, which are child dialogue nodes. If a node contains no responses, it is considered a **leaf** and exits.

#### dialogue_destroy(node)

Destroys a dialogue node and frees it associated memory. Child nodes are freed as well, so it is only necessary to call this function on the root node.

#### dialogue_add_response(node, response, child_node)

Adds a response to the dialogue node. "response" is the string displayed to access the child node. 

#### dialogue_add_line(node, page)

### Dialogue Runner

The dialogue runner controls execution of a dialogue. 

#### dialogue_runner_create()

#### dialogue_runner_destroy(run)

## JSON Format

WIP

````
{
  "tag" : string
  "speaker" : string
}
````