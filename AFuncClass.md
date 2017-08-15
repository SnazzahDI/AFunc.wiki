# `AFuncClass`

### Constructor

| Property | Type | Description |
|----------|------|-------------|
| dom | [[DOMElementRevolable|typedefs#domelementsresolvable]] | The element to utilize in this class. |
| parentdom | [[DOMElementRevolable|typedefs#domelementsresolvable]] | The parent to the element. |

### Functions
#### `tooltip` *-> [AFuncClass](#afuncclass)*
Adds a Discord-like tooltip to the element.

| Property | Type | Description |
|----------|------|-------------|
| direction | String | The direction of the tooltip. Can be either `top`, `bottom`, `left` or `right` |
| text | String | the Text to show in the tooltip. |
| options | [[TooltipOptions|typedefs#tooltipoptions]] | The options for the tooltip. *(Optional)* |

#### `unbindTooltip` *-> [AFuncClass](#afuncclass)*
Removes the tooltip from the element.