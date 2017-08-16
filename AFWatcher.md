# `AFWatcher` extends `EventEmitter`

### Events
#### `settingsEnter`
Fired when the user enters settings.

| Arguments | Type | Description |
|----------|------|-------------|
| type | String | The type of settings it is either `user` or `guild`. |

#### `settingsTab`
Fired when the user switches tabs in settings.

| Arguments | Type | Description |
|----------|------|-------------|
| tab | String | The text of the tab that was selected. |

#### `settingsExit`
Fired when the user exits the settings menu.

#### `userPopout`
Fired when the user opens a popout of a user.

| Arguments | Type | Description |
|----------|------|-------------|
| props | [[PopoutProperties|typedefs#popoutproperties]] | The properties of the popout. |

#### `userModal`
Fired when the user opens a popout of a user.

| Arguments | Type | Description |
|----------|------|-------------|
| user | DiscordUser | The user that is shown in the modal. |

#### `imageModal`
Fired when the user opens an image modal.

| Arguments | Type | Description |
|----------|------|-------------|
| url | String | The URL of the image being shown. |

#### `inviteModal`
Fired when the user opens an instant invite modal.

| Arguments | Type | Description |
|----------|------|-------------|
| url | String | The URL of the invite being shown. |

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

#### `nitroModal`
Fired when the user opens the Discord Nitro payment modal.