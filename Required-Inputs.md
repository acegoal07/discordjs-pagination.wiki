# Required Inputs

These settings are required for the pagination to run unless a way to run without is specified in the documentation

# Function breakdowns
These are breakdowns of what the functions do and how to use them

***
## `setPortal(portal, options)`
**Parameters**
* `portal` - This is the interface type either interaction or message
* `options` - This is an object containing additional options for the pagination

**Example**
```js
// Message example
.setPortal(message)
// Interaction example
.setPortal(interaction)
// Options example
.setPortal(interaction, {interaction_ephemeral})
```