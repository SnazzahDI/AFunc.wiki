# `AFuncClass`

### Constructor

| Property | Type | Description |
|----------|------|-------------|
| dom | DOMElementRevolable | The element to utilize in this class. |
| parentdom | DOMElementRevolable | The parent to the element. |

### Functions
#### `tooltip`
Adds a Discord-like tooltip to the element.

| Property | Type | Description |
|----------|------|-------------|
| direction | String | The direction of the tooltip. Can be either `top`, `bottom`, `left` or `right` |
| text | String | the Text to show in the tooltip. |
| options | TooltipOptions | The options for the tooltip. *(Optional)* |

#### `unbindTooltip`
Removes the tooltip from the element.