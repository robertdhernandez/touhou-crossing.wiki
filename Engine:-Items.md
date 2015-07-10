# JSON

`````
{
	"id" : {
		"name" : "string",
		"type" : ["furniture", "flower"],
		"cost" : integer,
	},
	
	...
}
`````

# Explanation

### ID
**Data type:** String

ID is the **unique** identifier that corresponds to this item. The engine accesses the item by this name. It is advised to use a name in all lower case and underscores for spaces. No two items can have the same ID.

### Name
**Data type:** String

The name of the item to display in game. Unlike the ID, it may have capital characters and spaces. The name is **not** unique, so multiple items *may* share the same name.

### Type
**Data type:** Enumerator

The type defines the icon and actions the player may perform on it. Certain types may require additional parameters.

### Cost
**Data type:** Integer

The amount of money the item costs to purchase. Sell value is **25%** of the cost, so take that into account if an item is sell-only.

## Additional Values

Pending