# TypeDefs

### TooltipOptions

| Property | Type | Description |
|----------|------|-------------|
| style | String | The style of the style of the tooltip, can be `error`, `warning`, `success` or `normal`. |
| sanitize | Boolean | Thether or not to sanitize the text within the tooltip. *(Optional, defaults to true)* |
| className | Boolean | A custom class name given to the tooltip. *(Optional)* |

### DialogOptions

| Property | Type | Description |
|----------|------|-------------|
| style | String | The style of the style of the tooltip, can be `error`, `warning`, `success` or `normal`. |
| sanitize | Boolean | Thether or not to sanitize the text within the tooltip. *(Optional, default to true)* |
| title | String | The title to the dialog |
| content | String, [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), Array <[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)> | The content in the dialog |
| buttons | [DialogButton](#dialogbutton), Array <[DialogButton](#dialogbutton)> | The buttons after the dialog |

### DialogOptions

| Property | Type | Description |
|----------|------|-------------|
| style | String | The style of the style of the tooltip, can be `error`, `warning`, `success` or `normal`. |
| sanitize | Boolean | Thether or not to sanitize the text within the tooltip. *(Optional, default to true)* |
| title | String | The title to the dialog |
| content | String, [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement), Array <[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)> | The content in the dialog |
| buttons | [DialogButton](#dialogbutton), Array <[DialogButton](#dialogbutton)> | The buttons after the dialog |

### DialogButton

| Property | Type | Description |
|----------|------|-------------|
| text | String | The text inside the button. |
| style | String | The style of the button. Can either be `default`, `outline`. *(Optional, defaults to `default`)* |
| onClick | Function, String | The callback when the button is clicked. If this is a string, it can only be `close` which closes the modal. *(Optional, defaults to `close`)* |

### DOMElementRevolable
Can be one of these things:
 - A DOMElement
 - A style tag
 - A JQuery object

### DiscordUser
A Discord user object given in the client.

#### Properties
| Property | Type | Description |
|----------|------|-------------|
| avatar | ?String | The avatar hash for the user |
| bot | Boolean | Whether or not the user is a bot |
| createdAt | Date | The date when the user was created |
| discriminator | String | The discriminator of the user |
| email | ?String | The user's email |
| flags | Number | The user's flags |
| id | String | The user's id |
| mfaEnabled | Boolean | Whether or not the user has 2 factor authentication enabled. This is only used when it's used against the user using the client. |
| mobile | Boolean | Whether or not the user authenticated their mobile device. This is only used when it's used against the user using the client. |
| phone | ?String | The user's phone number. This is only used when it's used against the user using the client. |
| premium | Boolean | Whether or not the user has Discord Nitro. This is only used when it's used against the user using the client. |
| tag | String | The user's username and tag joined with a `#`. |
| username | String | The user's username. |
| usernameLowerCase | String | The user's username in lower case. |
| verified | Boolean | Whether or not the user's account is verified. This is only used when it's used against the user using the client. |

#### Functions

##### getAvatarURL *-> String*
Gets the user's avatar URL in PNG format.

##### isLocalBot *-> Boolean*
Whether or not the user is a local bot.

### DiscordGuild
A Discord user object given in the client.

#### Properties
| Property | Type | Description |
|----------|------|-------------|
| acronym | String | The acronym for the guild |
| afkChannelId | ?String | The ID of the AFK Channel |
| afkTimeout | Number | The time needed to be idle to be moved into the AFK channel, in seconds |
| defaultMessageNotifications | Number | The default message [notifications level](https://discordapp.com/developers/docs/resources/guild#guild-object-default-message-notification-level) |
| explicitContentFilter | Number | The default explicit content [filter level](https://discordapp.com/developers/docs/resources/guild#guild-object-explicit-content-filter-level) |
| features | [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) | The features for the guild |
| icon | ?String | The icon hash for the guild |
| id | String | The guild's id |
| joinedAt | Date | The date when the user joined the guild |
| large | Boolean | Whether or not the guild is considered large. |
| mfaLevel | Number | The required [MFA level](https://discordapp.com/developers/docs/resources/guild#guild-object-mfa-level) for the guild |
| name | String | The guild's name. |
| id | String | The id of the owner of the guild |
| region | String | The region of the guild |
| roles | Object <String, [DiscordRole](#discordrole)> | The roles of the guild |
| splash | ?String | The splash hash for the guild |
| verificationLevel | Number | The level of [verification](https://discordapp.com/developers/docs/resources/guild#guild-object-verification-level) required for the guild |

#### Functions

##### isNew *-> Boolean*
Whether or not the guild is considered new to the client.

##### getIconURL *-> String*
Gets the guild's icon URL.

### DiscordRole

| Property | Type | Description |
|----------|------|-------------|
| color | Number | The color of the role. |
| colorString | ?String | The color of the role in hexadecimal. |
| managed | Boolean | Whether or not the role is managed by a bot or integration. |
| id | String | the role's id |
| name | String | the role's name |
| hoist | Boolean | Whether or not if this role is pinned in the user listing |
| position | Number | The role's position of this role |
| originalPosition | Number | The role's original position of this role |
| permissions | Number | The role's permission bit set |
| managed | Boolean | Whether this role is managed by an integration |
| mentionable | Boolean | Whether this role is mentionable |