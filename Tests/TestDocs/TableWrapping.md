# Tables that must not wrap

This document is not shipped: `CreateTestDocs` renders it in every theme so that the table classes `wrap_last_only` and `no_wrap` can be checked by eye (#57).

How to check:

1. On screen, make the window narrower step by step and compare the tables.
2. Below 600 pixels the tables scroll horizontally.
3. In the print preview no table may run off the page: the classes are defined in the screen style sheets only, so all cells wrap as in the first table.
4. In the print preview the last table is printed on landscape pages of its own, more than one; the pages before and after them are portrait.


## Without a class

The dates break at their hyphens once the window is narrow enough.

| Function | Lines | Last changed | Note |
|---|---|---|---|
| `GetRegistryID` | 23 | 2024-04-01 | Returns the ID under which the application is registered. The ID is read from the registry on Windows and from a configuration file on all other platforms. |
| `SetRegistryID` | 31 | 2023-11-17 | Writes a new ID. The old one is kept in a backup that can be restored with `RestoreRegistryID` as long as no other ID has been written since. |
| `RestoreRegistryID` | 112 | 2025-12-31 | Short note. |


## With `wrap_last_only`

Only the "Note" column wraps. The dates stay on one line.

| Function | Lines | Last changed | Note | {.wrap_last_only}
|---|---|---|---|
| `GetRegistryID` | 23 | 2024-04-01 | Returns the ID under which the application is registered. The ID is read from the registry on Windows and from a configuration file on all other platforms. |
| `SetRegistryID` | 31 | 2023-11-17 | Writes a new ID. The old one is kept in a backup that can be restored with `RestoreRegistryID` as long as no other ID has been written since. |
| `RestoreRegistryID` | 112 | 2025-12-31 | Short note. |


## With `no_wrap`

No cell wraps. The table gets as wide as its longest row and runs beyond the text.

| Function | Lines | Last changed | Note | {.no_wrap}
|---|---|---|---|
| `GetRegistryID` | 23 | 2024-04-01 | Returns the ID under which the application is registered. The ID is read from the registry on Windows and from a configuration file on all other platforms. |
| `SetRegistryID` | 31 | 2023-11-17 | Writes a new ID. The old one is kept in a backup that can be restored with `RestoreRegistryID` as long as no other ID has been written since. |
| `RestoreRegistryID` | 112 | 2025-12-31 | Short note. |


## Header cells still wrap

With `wrap_last_only` the long header of the second column may still wrap, while the data below it does not.

| Function | Number of lines in the function | Last changed | Note | {.wrap_last_only}
|---|---|---|---|
| `GetRegistryID` | 23 | 2024-04-01 | Returns the ID under which the application is registered. The ID is read from the registry on Windows and from a configuration file on all other platforms. |
| `SetRegistryID` | 31 | 2023-11-17 | Writes a new ID. The old one is kept in a backup that can be restored with `RestoreRegistryID` as long as no other ID has been written since. |
| `RestoreRegistryID` | 112 | 2025-12-31 | Short note. |


## Wide table printed in landscape

The classes `wrap_last_only` and `landscape` combined. On screen the dates stay on one line; in print the table is printed on landscape pages of its own. It is long enough to need more than one.

| Function | Lines | Last changed | Note | {.wrap_last_only .landscape}
|---|---|---|---|
| `GetRegistryID` | 17 | 2025-02-02 | Gets the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `SetRegistryID` | 24 | 2026-03-03 | Sets the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `RestoreRegistryID` | 31 | 2024-04-04 | Restores the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `DeleteRegistryID` | 38 | 2025-05-05 | Deletes the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CheckRegistryID` | 45 | 2026-06-06 | Checks the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `ListRegistryID` | 52 | 2024-07-07 | Lists the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CopyRegistryID` | 59 | 2025-08-08 | Copys the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `MoveRegistryID` | 66 | 2026-09-09 | Moves the RegistryID of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `GetUserName` | 73 | 2024-10-10 | Gets the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `SetUserName` | 80 | 2025-11-11 | Sets the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `RestoreUserName` | 87 | 2026-12-12 | Restores the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `DeleteUserName` | 94 | 2024-01-13 | Deletes the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CheckUserName` | 101 | 2025-02-14 | Checks the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `ListUserName` | 108 | 2026-03-15 | Lists the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CopyUserName` | 115 | 2024-04-16 | Copys the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `MoveUserName` | 122 | 2025-05-17 | Moves the UserName of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `GetFolder` | 129 | 2026-06-18 | Gets the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `SetFolder` | 136 | 2024-07-19 | Sets the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `RestoreFolder` | 143 | 2025-08-20 | Restores the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `DeleteFolder` | 10 | 2026-09-21 | Deletes the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CheckFolder` | 17 | 2024-10-22 | Checks the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `ListFolder` | 24 | 2025-11-23 | Lists the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CopyFolder` | 31 | 2026-12-24 | Copys the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `MoveFolder` | 38 | 2024-01-25 | Moves the Folder of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `GetSettings` | 45 | 2025-02-26 | Gets the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `SetSettings` | 52 | 2026-03-27 | Sets the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `RestoreSettings` | 59 | 2024-04-28 | Restores the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `DeleteSettings` | 66 | 2025-05-01 | Deletes the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CheckSettings` | 73 | 2026-06-02 | Checks the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `ListSettings` | 80 | 2024-07-03 | Lists the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CopySettings` | 87 | 2025-08-04 | Copys the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `MoveSettings` | 94 | 2026-09-05 | Moves the Settings of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `GetLicence` | 101 | 2024-10-06 | Gets the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `SetLicence` | 108 | 2025-11-07 | Sets the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `RestoreLicence` | 115 | 2026-12-08 | Restores the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `DeleteLicence` | 122 | 2024-01-09 | Deletes the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CheckLicence` | 129 | 2025-02-10 | Checks the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `ListLicence` | 136 | 2026-03-11 | Lists the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `CopyLicence` | 143 | 2024-04-12 | Copys the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |
| `MoveLicence` | 10 | 2025-05-13 | Moves the Licence of the application. On Windows the value is kept in the registry, on all other platforms in a configuration file in the user's home folder. |

This paragraph is printed on a portrait page again: it demonstrates that after the landscape table the print falls back to portrait.
