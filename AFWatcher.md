# `AFWatcher` extends `EventEmitter`

### Events
#### `settingsEnter`
Fired when the user enters settings.

| Property | Type | Description |
|----------|------|-------------|
| type | String | The type of settings it is either `user` or `guild`. |

#### `settingsTab`
Fired when the user switches tabs in settings.

| Property | Type | Description |
|----------|------|-------------|
| tab | String | The text of the tab that was selected. |

#### `settingsExit`
Fired when the user exits the settings menu.

#### `userPopout`
Fired when the user opens a popout of a user.

| Property | Type | Description |
|----------|------|-------------|
| props | Object | The properties of the popout. |
| props.user | ?DiscordUser | The user that is shown in the popout. Only shows in a guild context. |
| props.guild | ?DiscordGuild | The guild that is shown in the popout. Only shows in a guild context. |
| props.userId | DiscordGuild | The ID of the user that is shown in the popout. |

#### `userModal`
Fired when the user opens a popout of a user.

| Property | Type | Description |
|----------|------|-------------|
| user | DiscordUser | The user that is shown in the modal. |

#### `imageModal`
Fired when the user opens an image modal.

| Property | Type | Description |
|----------|------|-------------|
| url | String | The URL of the image being shown. |

#### `rtcConnection`
Fired when the user opens the RTC connection popout.

#### `autoCompletePopout`
Fired when the user opens the role autocomplete popout.

#### `auditLogsUserFilterPopout`
Fired when the user opens the user filter popout in audit logs.

#### `auditLogsActionFilterPopout`
Fired when the user opens the action filter popout in audit logs.

#### `regionSelectModal`
Fired when the user opens the region select modal.

#### `guildModal`
Fired when the user opens the guild join/create modal.

#### `quickSwitcher`
Fired when the user opens the quickswitcher.