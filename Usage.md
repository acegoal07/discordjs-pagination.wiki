> These are the functions that are used to setup the pagination

# Required functions breakdown
> These are breakdowns of what the functions do and how to use them
* <a href="#setPortal">`setPortal`</a> - This is used to set the way the pagination is going to interact with discord.js
* <a href="#setButtonList">`setButtonList`</a> - This is used to set the buttons to be used by the pagination
* <a href="#setPageList">`setPageList`</a> - This is used to set the pages used in the pagination
* <a href="#paginate">`paginate`</a> - This is used run the pagination

***
## `setPortal`
> This is used to set the way the pagination is going to interact with discord.js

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

***
## `setButtonList`
> This is used to set the buttons to be used by the pagination

**Parameters**
* `buttonList` - This is the interface type either interaction or message

**Example**
```js
// Using const
const ButtonList = [
   new ButtonBuilder()
      .setCustomId("previousbtn")
      .setLabel("Previous")
      .setStyle("Danger"),
   new ButtonBuilder()
      .setCustomId("nextbtn")
      .setLabel("Next")
      .setStyle("Success")
]
.setButtonList(buttonList)
// Inline
.setButtonList([
   new ButtonBuilder()
      .setCustomId("previousbtn")
      .setLabel("Previous")
      .setStyle("Danger"),
   new ButtonBuilder()
      .setCustomId("nextbtn")
      .setLabel("Next")
      .setStyle("Success")
])
```

***
## `setPageList`
> This is used to set the pages used in the pagination

**Parameters**
* `pageList` - This is the interface type either interaction or message

**Example**
```js
// Using const
const pageList = [
   new EmbedBuilder()
      .setTitle("Page 1")
      .setDescription("This is page 1"),
   new EmbedBuilder()
      .setTitle("Page 2")
      .setDescription("This is page 2")
]
.setPageList(pageList)
// Inline
.setPageList([
   new EmbedBuilder()
      .setTitle("Page 1")
      .setDescription("This is page 1"),
   new EmbedBuilder()
      .setTitle("Page 2")
      .setDescription("This is page 2")
])
```

***
## `paginate`
> This is used run the pagination for all the settings to work the paginate function need to be at the end of the functions

**Example**
```js
new Pagination()
   .setPortal()
   .setPageList(pageList)
   .setButtonList(buttonList)
   .paginate();
```

# Option functions breakdown
> This is a breakdown of functions that are used to enable or edit options
* <a href="#setTimeout">`setTimeout`</a> - This options is used to edit the default time before the buttons are disabled on the pagination

***
## `setTimeout`
> This options is used to edit the default time before the buttons are disabled on the pagination

**Parameters**
* `timeout` - This is the amount of time in milesconds

**Example**
```js
new Pagination()
   .setPortal()
   .setPageList(pageList)
   .setButtonList(buttonList)
   .setTimeout(15000)
   .paginate();
```