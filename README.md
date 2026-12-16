<!--
    This source file is part of the open source project
    ExpressionEngine User Guide (https://github.com/ExpressionEngine/ExpressionEngine-User-Guide)

    @link      https://expressionengine.com/
    @copyright Copyright (c) 2003-2020, Packet Tide, LLC (https://packettide.com)
    @license   https://expressionengine.com/license Licensed under Apache License, Version 2.0
-->

# Discussion Forum

The ExpressionEngine Discussion Forum Module allows you to create and manage a full-featured forum on your site. This includes everything from posting and replying to editing threads and private messaging other users. The Module also allows you to easily administer your forum both for setup and to create and assign Moderators and Administrators. You can even easily change the look and feel of your forum by simply applying another "theme" to it.

## Requirements

ExpressionEngine 6 or later.

## Features and Management

- [Setting Up Your Forums for the First Time](docs/setup.md)
- [Forum Boards and Aliases](docs/boards.md)
- [User Management](docs/user-management.md)
- [Forum Themes](docs/themes.md)
- [Forum Global Variables](docs/global-variables.md)
- [Signatures, Avatars and Member Photos](docs/signatures.md)
- [Displaying Recent Forum Topics in non-forum templates](docs/recent-topics.md)
- [Associating Channel Entries with Forum Topics](docs/channel-forum.md)
- [Other Features](docs/other-features.md)

## Changelog

### 5.2.0

- Fixed PHP 8.1 through 8.6 deprecation notices and warnings.
- Fixed a fatal error on some reply pages when the forum is shown in a template.
- Fixed "Notify moderators" settings not saving when creating forums and categories.
- Fixed moderator notification settings and notification recipients.
- Fixed links in report emails to moderators.
- Fixed newest-first pagination in threads.
- Fixed errors on the offline page, and when a topic or post was removed while a form was open.
- Fixed control panel errors when saving with no permission boxes ticked.
- Security hardening.

### 5.1.3

- Fixed PHP deprecation issues.
- Fixed bug where Superadmin were not given full permissions in rare cases.
- Fixed Invalid reference to PATH_ADDONS ([#5](https://github.com/ExpressionEngine/Forum/issues/5))

### 5.1.2

- Fixed PHP deprecation issues.
- Fixed a deprecated API call.

### 5.1.1

- Fixed template links in the control panel.

### 5.0.0

- Moved Forum add-on out of core.
