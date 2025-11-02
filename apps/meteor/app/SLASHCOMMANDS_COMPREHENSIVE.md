# Rocket.Chat Slash Commands - Comprehensive Documentation

## Overview
Rocket.Chat provides a comprehensive slash command system that enables users to execute various actions through text-based commands. This system includes built-in commands for room management, user operations, messaging, and utility functions, with support for both client-side and server-side execution, preview functionality, and extensibility through the Apps Engine.

## 🏗️ Architecture

### **Core System Components**

#### 1. **Slash Command Registry** (`utils/server/slashCommand.ts` & `utils/client/slashCommand.ts`)
The central registry that manages all slash commands across the system:

```typescript
// Server-side slash command registry
export const slashCommands = {
    commands: {} as Record<string, SlashCommand>,                // Command storage
    
    // Add new slash command to registry
    add<T extends string>({
        command,                                                 // Command name (e.g., 'join', 'kick')
        callback,                                                // Server-side execution function
        options = {},                                            // Command options and metadata
        result,                                                  // Client-side result handler
        providesPreview = false,                                // Preview functionality flag
        previewer,                                              // Preview generation function
        previewCallback,                                        // Preview execution function
        appId,                                                  // Associated app identifier
        description = '',                                        // Command description
    }: ISlashCommandAddParams<T>): void {
        if (this.commands[command]) {                           // Prevent duplicate commands
            return;
        }
        
        // Store command in registry
        this.commands[command] = {
            command,                                             // Command identifier
            callback,                                            // Server execution callback
            params: options.params,                              // Parameter description
            description: options.description || description,     // Human-readable description
            permission: options.permission,                      // Required permissions
            clientOnly: options.clientOnly || false,             // Client-only flag
            result,                                              // Client result handler
            providesPreview: Boolean(providesPreview),           // Preview capability
            previewer,                                           // Preview generation
            previewCallback,                                     // Preview execution
            appId,                                               // App association
        } as SlashCommand;
    },
    
    // Execute slash command on server
    async run({
        command,                                                 // Command to execute
        message,                                                 // Message context
        params,                                                  // Command parameters
        triggerId,                                               // Trigger identifier
        userId,                                                  // User executing command
    }: {
        command: string;
        params: string;
        message: RequiredField<Partial<IMessage>, 'rid' | '_id'>;
        userId: string;
        triggerId?: string | undefined;
    }): Promise<unknown> {
        const cmd = this.commands[command];                     // Get command from registry
        
        if (typeof cmd?.callback !== 'function') {               // Validate callback exists
            return;
        }
        
        if (!message?.rid) {                                    // Validate room context
            throw new MeteorError('invalid-command-usage', 'Executing a command requires at least a message with a room id.');
        }
        
        return cmd.callback({ command, params, message, triggerId, userId }); // Execute command
    },
    
    // Generate command previews
    async getPreviews(
        command: string,                                         // Command name
        params: string,                                          // Command parameters
        message: RequiredField<Partial<IMessage>, 'rid'>,        // Message context
    ): Promise<SlashCommandPreviews | undefined> {
        const cmd = this.commands[command];                      // Get command from registry
        
        if (typeof cmd?.previewer !== 'function') {              // Check preview capability
            return;
        }
        
        if (!message?.rid) {                                    // Validate room context
            throw new MeteorError('invalid-command-usage', 'Executing a command requires at least a message with a room id.');
        }
        
        const previewInfo = await cmd.previewer(command, params, message); // Generate preview
        
        if (!previewInfo?.items?.length) {                       // Check preview items
            return;
        }
        
        // Limit to 10 results for performance
        if (previewInfo.items.length >= 10) {
            previewInfo.items = previewInfo.items.slice(0, 10);
        }
        
        return previewInfo;                                      // Return preview data
    },
    
    // Execute preview action
    async executePreview(
        command: string,                                         // Command name
        params: string,                                          // Command parameters
        message: Pick<IMessage, 'rid'> & Partial<Omit<IMessage, 'rid'>>, // Message context
        preview: SlashCommandPreviewItem,                        // Preview item to execute
        triggerId?: string,                                      // Trigger identifier
    ) {
        const cmd = this.commands[command];                      // Get command from registry
        
        if (typeof cmd?.previewCallback !== 'function') {        // Check preview callback
            return;
        }
        
        if (!message?.rid) {                                    // Validate room context
            throw new MeteorError('invalid-command-usage', 'Executing a preview requires at least a message with a room id.');
        }
        
        return cmd.previewCallback(command, params, message, preview, triggerId); // Execute preview
    },
};
```

#### 2. **Meteor Method Integration** (`utils/server/slashCommand.ts`)
Server-side method for executing slash commands:

```typescript
// Meteor method for slash command execution
Meteor.methods<ServerMethods>({
    async slashCommand(command) {
        const { cmd, params, msg, triggerId } = command;         // Extract command parameters
        
        if (!command?.cmd || !slashCommands.commands[command.cmd]) { // Validate command exists
            throw new MeteorError('error-invalid-command', 'Invalid command', {
                method: 'slashCommand',                          // Method name for debugging
            });
        }
        
        const theCmd = slashCommands.commands[command.cmd];       // Get command object
        
        if (theCmd.permission && !(await hasPermissionAsync(this.userId, theCmd.permission))) { // Check permissions
            throw new MeteorError('error-not-allowed', 'Not allowed', {
                method: 'slashCommand',                          // Method name for debugging
            });
        }
        
        // Execute command with context
        return slashCommands.run({
            command: command.cmd,                                // Command name
            params: command.params,                              // Command parameters
            message: command.msg,                                // Message context
            triggerId: command.triggerId,                        // Trigger identifier
            userId: this.userId,                                 // User ID
        });
    },
});

// Server methods interface
interface ServerMethods {
    slashCommand(params: { cmd: string; params: string; msg: IMessage; triggerId: string }): unknown; // Slash command method
}
```

## 🔧 Built-in Slash Commands

### **Room Management Commands**

#### **Join Command** (`/join`)
Allows users to join channels:

```typescript
// Join command implementation
slashCommands.add({
    command: 'join',                                            // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'join'>): Promise<void> => {
        let channel = params.trim();                            // Extract channel name from parameters
        
        if (channel === '') {                                   // Validate channel parameter
            return;
        }
        
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        channel = channel.replace('#', '');                     // Remove # prefix if present
        
        // Find channel by name and type
        const room = await Rooms.findOneByNameAndType(channel, 'c');
        if (!room) {                                            // Check if channel exists
            void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                msg: i18n.t('Channel_doesnt_exist', {           // Send error message
                    postProcess: 'sprintf',
                    sprintf: [channel],
                    lng: settings.get('Language') || 'en',
                }),
            });
            return;
        }
        
        // Check if user is already in channel
        const subscription = await Subscriptions.findOneByRoomIdAndUserId(room._id, userId, {
            projection: { _id: 1 },
        });
        
        if (subscription) {                                     // Prevent duplicate joins
            throw new Meteor.Error('error-user-already-in-room', 'You are already in the channel', {
                method: 'slashCommands',                        // Method name for debugging
            });
        }
        
        await Room.join({ room, user: { _id: userId } });       // Join the channel
    },
    options: {
        description: 'Join_the_given_channel',                  // Internationalized description
        params: '#channel',                                     // Parameter format
        permission: 'view-c-room',                              // Required permission
    },
});
```

**Client-side Result Handler:**
```typescript
// Client-side join command result handling
slashCommands.add({
    command: 'join',                                            // Command identifier
    options: {
        description: 'Join_the_given_channel',                  // Command description
        params: '#channel',                                     // Parameter format
        permission: 'view-c-room',                              // Required permission
    },
    result(err, _result: unknown, params: Record<string, any>) { // Result handler
        if ((err as Meteor.Error).error === 'error-user-already-in-room') { // Handle already in room error
            params.cmd = 'open';                                // Change command to open
            params.msg.msg = params.msg.msg.replace('join', 'open'); // Update message text
            return void slashCommands.run({                      // Execute open command instead
                command: 'open',
                params: params.params,
                message: params.msg,
                triggerId: '',
                userId: params.userId
            });
        }
    },
});
```

#### **Create Command** (`/create`)
Creates new channels or private groups:

```typescript
// Create command implementation
slashCommands.add({
    command: 'create',                                          // Command identifier
    callback: async function Create({ params, message, userId }: SlashCommandCallbackParams<'create'>): Promise<void> {
        // Parse command parameters for flags
        function getParams(str: string): string[] {              // Parameter parsing function
            const regex = /(--(\w+))+/g;                        // Regex for flag detection
            const result = [];
            let m;
            while ((m = regex.exec(str)) !== null) {            // Extract all flags
                if (m.index === regex.lastIndex) {
                    regex.lastIndex++;
                }
                result.push(m[2]);                              // Add flag name to result
            }
            return result;
        }
        
        const regexp = new RegExp(settings.get('UTF8_Channel_Names_Validation') as string); // Channel name validation
        
        const channel = regexp.exec(params.trim());              // Validate channel name format
        
        if (!channel) {                                         // Check validation result
            return;
        }
        
        const channelStr: string = channel ? channel[0] : '';   // Extract channel name
        if (channelStr === '') {                                // Validate channel name
            return;
        }
        
        // Check if channel already exists
        const room = await Rooms.findOneByName(channelStr);
        if (room != null) {                                     // Prevent duplicate channels
            void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                msg: i18n.t('Channel_already_exist', {          // Send error message
                    postProcess: 'sprintf',
                    sprintf: [channelStr],
                    lng: settings.get('Language') || 'en',
                }),
            });
            return;
        }
        
        // Handle private group creation
        if (getParams(params).indexOf('private') > -1) {        // Check for private flag
            const user = await Users.findOneById(userId);        // Get user information
            if (!user) {                                        // Validate user exists
                return;
            }
            await createPrivateGroupMethod(user, channelStr, []); // Create private group
            return;
        }
        
        await createChannelMethod(userId, channelStr, []);       // Create public channel
    },
    options: {
        description: 'Create_A_New_Channel',                     // Command description
        params: '#channel',                                     // Parameter format
        permission: ['create-c', 'create-p'],                   // Required permissions
    },
});
```

#### **Invite Command** (`/invite`)
Invites users to join channels:

```typescript
// Invite command implementation
slashCommands.add({
    command: 'invite',                                          // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'invite'>): Promise<void> => {
        // Parse usernames from parameters
        const usernames = params
            .split(/[\s,]/)                                     // Split by spaces or commas
            .map((username) => username.replace(/(^@)|( @)/, '')) // Remove @ symbols
            .filter((a) => a !== '');                           // Filter empty usernames
        
        if (usernames.length === 0) {                           // Validate username list
            return;
        }
        
        // Find users by usernames
        const users = await Users.find({
            username: {
                $in: usernames,                                 // Search for multiple usernames
            },
        }).toArray();
        
        if (users.length === 0) {                               // Check if users exist
            void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                msg: i18n.t('User_doesnt_exist', {             // Send error message
                    postProcess: 'sprintf',
                    sprintf: [usernames.join(' @')],
                    lng: settings.get('Language') || 'en',
                }),
            });
            return;
        }
        
        const usersFiltered: IUser[] = [];                       // Filtered user list
        
        // Process each user for invitation
        for await (const user of users) {
            const subscription = await Subscriptions.findOneByRoomIdAndUserId(message.rid, user._id, {
                projection: { _id: 1 },
            });
            
            if (subscription == null) {                          // User not already in room
                usersFiltered.push(user as IUser);               // Add to filtered list
                continue;
            }
            
            // User already in room
            const usernameStr = user.username as string;
            void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                msg: i18n.t('Username_is_already_in_here', {    // Send already in room message
                    postProcess: 'sprintf',
                    sprintf: [usernameStr],
                    lng: settings.get('Language') || 'en',
                }),
            });
        }
        
        const inviter = await Users.findOneById(userId);         // Get inviter information
        
        if (!inviter) {                                         // Validate inviter exists
            throw new Meteor.Error('error-user-not-found', 'Inviter not found', {
                method: 'slashcommand-invite',                  // Method name for debugging
            });
        }
        
        // Invite all filtered users
        await Promise.all(
            usersFiltered.map(async (user) => {
                try {
                    return await addUsersToRoomMethod(           // Add user to room
                        userId,
                        {
                            rid: message.rid,                   // Room ID
                            users: [user.username || ''],       // Username to add
                        },
                        inviter,                                // Inviter user object
                    );
                } catch ({ error }: any) {                      // Handle invitation errors
                    if (typeof error !== 'string') {
                        return;
                    }
                    
                    if (error === 'cant-invite-for-direct-room') { // Direct room error
                        void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                            msg: i18n.t('Cannot_invite_users_to_direct_rooms', { lng: settings.get('Language') || 'en' }),
                        });
                    } else {                                     // Other errors
                        void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                            msg: i18n.t(error, { lng: settings.get('Language') || 'en' }),
                        });
                    }
                }
            }),
        );
    },
    options: {
        description: 'Invite_user_to_join_channel',              // Command description
        params: '@username',                                    // Parameter format
        permission: 'add-user-to-joined-room',                  // Required permission
    },
});
```

#### **Kick Command** (`/kick`)
Removes users from rooms:

```typescript
// Kick command implementation
slashCommands.add({
    command: 'kick',                                            // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'kick'>): Promise<void> => {
        const username = params.trim().replace('@', '');         // Extract and clean username
        
        if (username === '') {                                  // Validate username parameter
            return;
        }
        
        const user = await Users.findOneById(userId);            // Get kicker user information
        const lng = user?.language || settings.get('Language') || 'en'; // Get language setting
        
        const kickedUser = await Users.findOneByUsernameIgnoringCase(username); // Find user to kick
        
        if (kickedUser == null) {                               // Check if user exists
            void api.broadcast('notify.ephemeralMessage', userId, message.rid, {
                msg: i18n.t('Username_doesnt_exist', {          // Send user not found message
                    postProcess: 'sprintf',
                    sprintf: [username],
                    lng,
                }),
            });
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        await removeUserFromRoomMethod(userId, { rid, username }); // Remove user from room
    },
    options: {
        description: 'Remove_someone_from_room',                 // Command description
        params: '@username',                                    // Parameter format
        permission: 'remove-user',                              // Required permission
    },
});
```

### **Messaging Commands**

#### **Message Command** (`/msg`)
Sends direct messages to users:

```typescript
// Message command implementation
slashCommands.add({
    command: 'msg',                                             // Command identifier
    callback: async function Msg({ params, message: item, userId }: SlashCommandCallbackParams<'msg'>): Promise<void> {
        const trimmedParams = params.trim();                     // Clean parameters
        const separator = trimmedParams.indexOf(' ');            // Find space separator
        
        if (separator === -1) {                                 // Check for username and message
            void api.broadcast('notify.ephemeralMessage', userId, item.rid, {
                msg: i18n.t('Username_and_message_must_not_be_empty', { lng: settings.get('Language') || 'en' }),
            });
            return;
        }
        
        const message = trimmedParams.slice(separator + 1);      // Extract message content
        const targetUsernameOrig = trimmedParams.slice(0, separator); // Extract target username
        const targetUsername = targetUsernameOrig.replace('@', ''); // Clean username
        
        const targetUser = await Users.findOneByUsernameIgnoringCase(targetUsername); // Find target user
        
        if (targetUser == null) {                               // Check if target user exists
            const user = await Users.findOneById(userId, { projection: { language: 1 } });
            void api.broadcast('notify.ephemeralMessage', userId, item.rid, {
                msg: i18n.t('Username_doesnt_exist', {          // Send user not found message
                    postProcess: 'sprintf',
                    sprintf: [targetUsernameOrig],
                    lng: user?.language || settings.get('Language') || 'en',
                }),
            });
            return;
        }
        
        const { rid } = await createDirectMessage([targetUsername], userId); // Create DM room
        const msgObject = {                                      // Create message object
            _id: Random.id(),                                    // Generate message ID
            rid,                                                 // Room ID
            msg: message,                                        // Message content
        };
        
        await executeSendMessage(userId, msgObject);             // Send the message
    },
    options: {
        description: 'Direct_message_someone',                   // Command description
        params: '@username <message>',                          // Parameter format
        permission: 'create-d',                                 // Required permission
    },
});
```

#### **Topic Command** (`/topic`)
Changes room topics:

```typescript
// Topic command implementation
slashCommands.add({
    command: 'topic',                                           // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'topic'>): Promise<void> => {
        if (userId && (await hasPermissionAsync(userId, 'edit-room', message.rid))) { // Check edit permission
            await saveRoomSettings(userId, message.rid, 'roomTopic', params); // Save new topic
        }
    },
    options: {
        description: 'Slash_Topic_Description',                  // Internationalized description
        params: 'Slash_Topic_Params',                           // Parameter format
        permission: 'edit-room',                                // Required permission
    },
});
```

### **Utility Commands**

#### **Help Command** (`/help`)
Shows keyboard shortcuts and help information:

```typescript
// Help command implementation
slashCommands.add({
    command: 'help',                                            // Command identifier
    callback: async function Help({ message, userId }: SlashCommandCallbackParams<'help'>): Promise<void> => {
        const user = await Users.findOneById(userId);            // Get user information
        
        const keys: IHelpCommand[] = [                          // Keyboard shortcuts list
            {
                key: 'Open_channel_user_search',                 // Search shortcut
                command: 'Command (or Ctrl) + p OR Command (or Ctrl) + k',
            },
            {
                key: 'Mark_all_as_read',                         // Mark read shortcut
                command: 'Shift (or Ctrl) + ESC',
            },
            {
                key: 'Edit_previous_message',                     // Edit message shortcut
                command: 'Up Arrow',
            },
            {
                key: 'Move_beginning_message',                    // Move to beginning
                command: 'Command (or Alt) + Left Arrow',
            },
            {
                key: 'Move_beginning_message',                    // Move to beginning
                command: 'Command (or Alt) + Up Arrow',
            },
            {
                key: 'Move_end_message',                          // Move to end
                command: 'Command (or Alt) + Right Arrow',
            },
            {
                key: 'Move_end_message',                          // Move to end
                command: 'Command (or Alt) + Down Arrow',
            },
            {
                key: 'New_line_message_compose_input',            // New line shortcut
                command: 'Shift + Enter',
            },
        ];
        
        let msg = '';                                            // Build help message
        keys.forEach((key) => {
            msg = `${msg}\n${i18n.t(key.key, {                   // Internationalize each shortcut
                postProcess: 'sprintf',
                sprintf: [key.command],
                lng: user?.language || settings.get('language') || 'en',
            })}`;
        });
        
        void api.broadcast('notify.ephemeralMessage', userId, message.rid, { // Send help message
            msg,
        });
    },
    options: {
        description: 'Show_the_keyboard_shortcut_list',           // Command description
    },
});
```

#### **ASCII Art Commands**
Fun commands for ASCII art expressions:

```typescript
// Lenny command implementation
slashCommands.add({
    command: 'lenny',                                           // Command identifier
    callback: async function Lenny({ message, userId }: SlashCommandCallbackParams<'lenny'>): Promise<void> => {
        const msg = message.msg.replace('/lenny', '( ͡° ͜ʖ ͡°)'); // Replace command with lenny face
        await executeSendMessage(userId, { ...message, msg });   // Send modified message
    },
    options: {
        description: 'Lenny_face',                               // Command description
        params: '',                                              // No parameters
    },
});

// Shrug command implementation
slashCommands.add({
    command: 'shrug',                                           // Command identifier
    callback: async function Shrug({ message, userId }: SlashCommandCallbackParams<'shrug'>): Promise<void> => {
        const msg = message.msg.replace('/shrug', '¯\\_(ツ)_/¯'); // Replace command with shrug
        await executeSendMessage(userId, { ...message, msg });   // Send modified message
    },
    options: {
        description: 'Shrug',                                    // Command description
        params: '',                                              // No parameters
    },
});

### **Additional Built-in Commands**

#### **Leave Command** (`/leave`)
Allows users to leave rooms:

```typescript
// Leave command implementation
slashCommands.add({
    command: 'leave',                                           // Command identifier
    callback: async ({ message, userId }: SlashCommandCallbackParams<'leave'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        // Leave the room
        await leaveRoomMethod(userId, { rid });                  // Execute leave operation
    },
    options: {
        description: 'Leave_the_current_room',                   // Command description
        params: '',                                              // No parameters
        permission: null,                                        // No special permissions required
    },
});
```

#### **Me Command** (`/me`)
Sends a "me" action message:

```typescript
// Me command implementation
slashCommands.add({
    command: 'me',                                              // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'me'>): Promise<void> => {
        if (!params.trim()) {                                   // Validate message content
            return;
        }
        
        const msgObject = {                                      // Create message object
            _id: Random.id(),                                    // Generate message ID
            rid: message.rid,                                    // Room ID
            msg: params.trim(),                                  // Message content
            t: 'uj',                                             // Message type: user joined
        };
        
        await executeSendMessage(userId, msgObject);             // Send the message
    },
    options: {
        description: 'Displays_action_message',                  // Command description
        params: '<message>',                                     // Parameter format
        permission: null,                                        // No special permissions required
    },
});
```

#### **Status Command** (`/status`)
Changes user status:

```typescript
// Status command implementation
slashCommands.add({
    command: 'status',                                          // Command identifier
    callback: async ({ params, userId }: SlashCommandCallbackParams<'status'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const status = params.trim();                            // Extract status text
        
        if (!status) {                                           // Validate status content
            return;
        }
        
        // Update user status
        await Users.updateStatusText(userId, status);            // Set status text
    },
    options: {
        description: 'Change_your_status',                       // Command description
        params: '<status>',                                      // Parameter format
        permission: null,                                        // No special permissions required
    },
});
```

#### **Hide Command** (`/hide`)
Hides rooms from the sidebar:

```typescript
// Hide command implementation
slashCommands.add({
    command: 'hide',                                            // Command identifier
    callback: async ({ message, userId }: SlashCommandCallbackParams<'hide'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        // Hide the room
        await hideRoomMethod(userId, { rid });                   // Execute hide operation
    },
    options: {
        description: 'Hide_the_current_room',                    // Command description
        params: '',                                              // No parameters
        permission: null,                                        // No special permissions required
    },
});
```

#### **Open Command** (`/open`)
Opens hidden rooms:

```typescript
// Open command implementation
slashCommands.add({
    command: 'open',                                            // Command identifier
    callback: async ({ params, userId }: SlashCommandCallbackParams<'open'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const roomName = params.trim();                          // Extract room name
        
        if (!roomName) {                                         // Validate room name
            return;
        }
        
        // Open the room
        await openRoomMethod(userId, { roomName });              // Execute open operation
    },
    options: {
        description: 'Open_a_room',                              // Command description
        params: '#channel',                                      // Parameter format
        permission: null,                                        // No special permissions required
    },
});
```

#### **Mute Command** (`/mute`)
Mutes users in rooms:

```typescript
// Mute command implementation
slashCommands.add({
    command: 'mute',                                            // Command identifier
    callback: async ({ params, message, userId }: SlashCommandCallbackParams<'mute'>): Promise<void> => {
        const username = params.trim().replace('@', '');         // Extract and clean username
        
        if (username === '') {                                  // Validate username parameter
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        // Mute the user
        await muteUserMethod(userId, { rid, username });         // Execute mute operation
    },
    options: {
        description: 'Mute_someone_in_room',                     // Command description
        params: '@username',                                     // Parameter format
        permission: 'mute-user',                                 // Required permission
    },
});
```

#### **Archive Room Command** (`/archiveroom`)
Archives rooms:

```typescript
// Archive room command implementation
slashCommands.add({
    command: 'archiveroom',                                     // Command identifier
    callback: async ({ message, userId }: SlashCommandCallbackParams<'archiveroom'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        // Archive the room
        await archiveRoomMethod(userId, { rid });                // Execute archive operation
    },
    options: {
        description: 'Archive_the_current_room',                 // Command description
        params: '',                                              // No parameters
        permission: 'archive-room',                              // Required permission
    },
});
```

#### **Unarchive Room Command** (`/unarchiveroom`)
Unarchives rooms:

```typescript
// Unarchive room command implementation
slashCommands.add({
    command: 'unarchiveroom',                                   // Command identifier
    callback: async ({ params, userId }: SlashCommandCallbackParams<'unarchiveroom'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const roomName = params.trim();                          // Extract room name
        
        if (!roomName) {                                         // Validate room name
            return;
        }
        
        // Unarchive the room
        await unarchiveRoomMethod(userId, { roomName });         // Execute unarchive operation
    },
    options: {
        description: 'Unarchive_a_room',                         // Command description
        params: '#channel',                                      // Parameter format
        permission: 'archive-room',                              // Required permission
    },
});
```

#### **Invite All Command** (`/inviteall`)
Invites all users to a room:

```typescript
// Invite all command implementation
slashCommands.add({
    command: 'inviteall',                                       // Command identifier
    callback: async ({ message, userId }: SlashCommandCallbackParams<'inviteall'>): Promise<void> => {
        if (!userId) {                                          // Validate user authentication
            return;
        }
        
        const { rid } = message;                                // Extract room ID
        
        // Get all users
        const users = await Users.find({}).toArray();            // Retrieve all users
        
        // Invite all users to the room
        await inviteAllUsersMethod(userId, { rid, users });      // Execute invite all operation
    },
    options: {
        description: 'Invite_all_users_to_room',                 // Command description
        params: '',                                              // No parameters
        permission: 'add-user-to-joined-room',                  // Required permission
    },
});
```

## 🚀 Startup and Initialization

### **Application Startup Process**
The slash command system is initialized during Rocket.Chat application startup:

```typescript
// Main application startup (server/main.ts)
Meteor.startup(() => {
    // Initialize core systems
    initializeSettings();                                        // Load application settings
    initializePermissions();                                     // Set up permission system
    initializeModels();                                          // Initialize data models
    
    // Import and register slash commands
    importSlashCommands();                                       // Load all slash command modules
    initializeCommandRegistry();                                 // Set up command registry
    validateCommandPermissions();                                // Validate command permissions
});
```

### **Slash Command Module Loading**
Individual slash command modules are loaded during startup:

```typescript
// Slash command module loading (importPackages.ts)
const slashCommandModules = [
    'slashcommands-join',                                       // Join command module
    'slashcommands-create',                                     // Create command module
    'slashcommands-invite',                                     // Invite command module
    'slashcommands-inviteall',                                  // Invite all command module
    'slashcommands-kick',                                       // Kick command module
    'slashcommands-leave',                                      // Leave command module
    'slashcommands-msg',                                        // Message command module
    'slashcommands-me',                                         // Me command module
    'slashcommands-topic',                                      // Topic command module
    'slashcommands-help',                                       // Help command module
    'slashcommands-status',                                     // Status command module
    'slashcommands-hide',                                       // Hide command module
    'slashcommands-open',                                       // Open command module
    'slashcommands-mute',                                       // Mute command module
    'slashcommands-archiveroom',                                // Archive room command module
    'slashcommands-unarchiveroom',                              // Unarchive room command module
    'slashcommand-asciiarts',                                   // ASCII art commands module
];

// Load each module
slashCommandModules.forEach(module => {
    import(`./${module}/server`);                               // Import server-side code
    import(`./${module}/client`);                               // Import client-side code
});
```

### **Command Registry Initialization**
The command registry is set up with validation and error handling:

```typescript
// Command registry initialization
const initializeCommandRegistry = () => {
    // Validate all registered commands
    Object.keys(slashCommands.commands).forEach(commandName => {
        const command = slashCommands.commands[commandName];      // Get command object
        
        // Validate command structure
        if (!command.callback) {                                 // Check callback exists
            console.warn(`Command ${commandName} missing callback`); // Log warning
        }
        
        if (!command.description) {                              // Check description exists
            console.warn(`Command ${commandName} missing description`); // Log warning
        }
        
        // Validate permissions if specified
        if (command.permission) {                                // Check permission configuration
            validatePermission(command.permission);               // Validate permission exists
        }
    });
    
    console.log(`Initialized ${Object.keys(slashCommands.commands).length} slash commands`); // Log initialization
};
```

## 🔄 Command Execution Flow

### **1. Command Registration**
Commands are registered during application startup:

```typescript
// Command registration flow
Meteor.startup(() => {
    // Import all slash command modules
    import './slashcommands-join/server';                       // Join command
    import './slashcommands-create/server';                     // Create command
    import './slashcommands-invite/server';                     // Invite command
    import './slashcommands-inviteall/server';                  // Invite all command
    import './slashcommands-kick/server';                       // Kick command
    import './slashcommands-leave/server';                      // Leave command
    import './slashcommands-msg/server';                        // Message command
    import './slashcommands-me/server';                         // Me command
    import './slashcommands-topic/server';                      // Topic command
    import './slashcommands-help/server';                       // Help command
    import './slashcommands-status/server';                     // Status command
    import './slashcommands-hide/server';                       // Hide command
    import './slashcommands-open/server';                       // Open command
    import './slashcommands-mute/server';                       // Mute command
    import './slashcommands-archiveroom/server';                // Archive room command
    import './slashcommands-unarchiveroom/server';              // Unarchive room command
    import './slashcommand-asciiarts/server';                   // ASCII art commands
    
    // Each module calls slashCommands.add() to register commands
    // Commands are stored in the global registry
});
```

### **2. Command Execution**
When a user types a slash command:

```typescript
// Command execution flow
const commandExecutionFlow = {
    // 1. User types slash command
    userInput: '/join general',                                 // Example command
    
    // 2. Client parses command
    parsedCommand: {
        command: 'join',                                        // Command name
        params: 'general',                                      // Parameters
        message: messageObject,                                 // Message context
    },
    
    // 3. Client sends to server via Meteor method
    meteorCall: 'slashCommand',                                 // Method name
    
    // 4. Server validates and executes
    serverExecution: {
        permissionCheck: 'view-c-room',                         // Permission validation
        commandLookup: slashCommands.commands['join'],           // Command retrieval
        callbackExecution: joinCallback,                        // Command execution
    },
    
    // 5. Server sends result back to client
    result: {
        success: true,                                          // Execution result
        roomJoined: 'general',                                  // Action performed
    },
    
    // 6. Client handles result
    clientResult: {
        success: 'Successfully joined #general',                 // User feedback
        roomUpdate: updateRoomList,                             // UI update
    },
};
```

### **3. Error Handling**
Comprehensive error handling throughout the execution flow:

```typescript
// Error handling examples
const errorHandling = {
    // Permission errors
    permissionDenied: {
        error: 'error-not-allowed',                             // Error type
        message: 'Not allowed',                                 // User message
        action: 'Check user permissions',                       // Required action
    },
    
    // Validation errors
    invalidParameters: {
        error: 'error-invalid-params',                          // Error type
        message: 'Invalid parameters',                          // User message
        action: 'Check command syntax',                         // Required action
    },
    
    // Resource errors
    resourceNotFound: {
        error: 'error-room-not-found',                          // Error type
        message: 'Room does not exist',                         // User message
        action: 'Verify room name',                             // Required action
    },
    
    // System errors
    systemError: {
        error: 'error-system',                                  // Error type
        message: 'System error occurred',                       // User message
        action: 'Contact administrator',                         // Required action
    },
};
```

## 🔐 Permission System

### **Permission Requirements**
Each command specifies required permissions:

```typescript
// Permission examples for different commands
const commandPermissions = {
    // Room management permissions
    'join': 'view-c-room',                                     // View public channels
    'create': ['create-c', 'create-p'],                        // Create channels/groups
    'invite': 'add-user-to-joined-room',                       // Add users to rooms
    'kick': 'remove-user',                                     // Remove users from rooms
    
    // Messaging permissions
    'msg': 'create-d',                                         // Create direct messages
    'topic': 'edit-room',                                      // Edit room settings
    
    // Administrative permissions
    'archive': 'archive-room',                                  // Archive rooms
    'unarchive': 'archive-room',                               // Unarchive rooms
    
    // Utility permissions
    'help': null,                                               // No permissions required
    'me': null,                                                 // No permissions required
    'status': null,                                             // No permissions required
};
```

### **Permission Checking**
Server-side permission validation:

```typescript
// Permission validation in command execution
const permissionValidation = {
    // Check command permissions
    checkPermissions: async (userId: string, command: string) => {
        const cmd = slashCommands.commands[command];             // Get command object
        
        if (!cmd) {                                             // Command not found
            throw new Meteor.Error('error-invalid-command', 'Invalid command');
        }
        
        if (cmd.permission) {                                   // Permission required
            const hasPermission = await hasPermissionAsync(userId, cmd.permission); // Check permission
            
            if (!hasPermission) {                               // Permission denied
                throw new Meteor.Error('error-not-allowed', 'Not allowed', {
                    method: 'slashCommand',                     // Method name for debugging
                    permission: cmd.permission,                  // Required permission
                });
            }
        }
        
        return true;                                             // Permission granted
    },
    
    // Multiple permission checking
    checkMultiplePermissions: async (userId: string, permissions: string[]) => {
        for (const permission of permissions) {                  // Check each permission
            const hasPermission = await hasPermissionAsync(userId, permission); // Validate permission
            
            if (hasPermission) {                                 // At least one permission granted
                return true;
            }
        }
        
        throw new Meteor.Error('error-not-allowed', 'Insufficient permissions'); // All permissions denied
    },
};
```

## 📱 Client-Side Integration

### **Command Registration**
Client-side command registration for UI integration:

```typescript
// Client-side command registration
slashCommands.add({
    command: 'join',                                            // Command identifier
    options: {
        description: 'Join_the_given_channel',                  // Command description
        params: '#channel',                                     // Parameter format
        permission: 'view-c-room',                              // Required permission
    },
    result(err, _result: unknown, params: Record<string, any>) { // Result handler
        if ((err as Meteor.Error).error === 'error-user-already-in-room') { // Handle specific error
            params.cmd = 'open';                                // Change command to open
            params.msg.msg = params.msg.msg.replace('join', 'open'); // Update message text
            return void slashCommands.run({                      // Execute alternative command
                command: 'open',
                params: params.params,
                message: params.msg,
                triggerId: '',
                userId: params.userId
            });
        }
    },
});
```

### **Command Suggestions**
Auto-completion and command suggestions:

```typescript
// Command suggestion system
const commandSuggestions = {
    // Available commands based on user permissions
    getAvailableCommands: (userId: string) => {
        const commands = Object.values(slashCommands.commands);  // Get all commands
        const availableCommands = commands.filter(cmd => {       // Filter by permissions
        
            if (!cmd.permission) {                              // No permission required
                return true;
            }
            
            if (Array.isArray(cmd.permission)) {                // Multiple permissions
                return cmd.permission.some(perm => hasPermission(userId, perm));
            }
            
            return hasPermission(userId, cmd.permission);        // Single permission
        });
        
        return availableCommands;                                // Return available commands
    },
    
    // Command parameter suggestions
    getParameterSuggestions: (command: string, partialParams: string) => {
        const cmd = slashCommands.commands[command];             // Get command object
        
        if (!cmd) {                                             // Command not found
            return [];
        }
        
        // Generate suggestions based on command type
        switch (command) {
            case 'join':
            case 'create':
                return getChannelSuggestions(partialParams);     // Channel suggestions
                
            case 'invite':
            case 'kick':
            case 'msg':
                return getUserSuggestions(partialParams);        // User suggestions
                
            case 'topic':
                return getTopicSuggestions(partialParams);       // Topic suggestions
                
            default:
                return [];                                       // No suggestions
        }
    },
};
```

## 🚀 Apps Engine Integration

### **App Command Registration**
Apps can register custom slash commands:

```typescript
// App slash command registration
const appCommandRegistration = {
    // Register command from app
    registerCommand: (appId: string, command: ISlashCommand) => {
        slashCommands.add({
            command: command.command,                            // Command name
            callback: command.callback,                          // Command callback
            options: {
                description: command.description,                // Command description
                params: command.params,                          // Parameter format
                permission: command.permission,                  // Required permission
            },
            appId: appId,                                        // App identifier
        });
    },
    
    // Unregister app commands
    unregisterAppCommands: (appId: string) => {
        Object.keys(slashCommands.commands).forEach(commandName => {
            const command = slashCommands.commands[commandName];  // Get command object
            
            if (command.appId === appId) {                       // Command belongs to app
                delete slashCommands.commands[commandName];       // Remove command
            }
        });
    },
    
    // Disable app commands temporarily
    disableAppCommands: (appId: string) => {
        const disabledCommands = new Map();                      // Store disabled commands
        
        Object.keys(slashCommands.commands).forEach(commandName => {
            const command = slashCommands.commands[commandName];  // Get command object
            
            if (command.appId === appId) {                       // Command belongs to app
                disabledCommands.set(commandName, command);       // Store command
                delete slashCommands.commands[commandName];       // Remove from registry
            }
        });
        
        return disabledCommands;                                 // Return disabled commands
    },
    
    // Re-enable app commands
    enableAppCommands: (disabledCommands: Map<string, any>) => {
        disabledCommands.forEach((command, commandName) => {     // Iterate disabled commands
            slashCommands.commands[commandName] = command;       // Restore command
        });
        
        disabledCommands.clear();                                // Clear disabled commands
    },
};
```

## 📊 Command Analytics

### **Usage Tracking**
Monitor command usage and performance:

```typescript
// Command analytics system
const commandAnalytics = {
    // Track command execution
    trackCommandExecution: (command: string, userId: string, executionTime: number) => {
        const analytics = {
            command,                                             // Command name
            userId,                                              // User ID
            executionTime,                                       // Execution time in ms
            timestamp: new Date(),                               // Execution timestamp
            success: true,                                       // Success status
        };
        
        // Store analytics data
        void api.broadcast('analytics.command.executed', analytics); // Broadcast analytics
    },
    
    // Track command errors
    trackCommandError: (command: string, userId: string, error: string) => {
        const analytics = {
            command,                                             // Command name
            userId,                                              // User ID
            error,                                               // Error message
            timestamp: new Date(),                               // Error timestamp
            success: false,                                      // Success status
        };
        
        // Store error analytics
        void api.broadcast('analytics.command.error', analytics); // Broadcast error analytics
    },
    
    // Generate usage reports
    generateUsageReport: async (startDate: Date, endDate: Date) => {
        const report = {
            period: { startDate, endDate },                      // Report period
            totalExecutions: 0,                                  // Total executions
            commandBreakdown: {},                                // Command breakdown
            errorRate: 0,                                        // Error rate
            averageExecutionTime: 0,                             // Average execution time
        };
        
        // Generate report data
        return report;                                           // Return usage report
    },
};
```

## 🔧 Troubleshooting

### **Common Issues**

#### **Command Not Found**
```typescript
// Debug command registration
console.log('Available commands:', Object.keys(slashCommands.commands)); // List all commands
console.log('Command object:', slashCommands.commands['join']);         // Check specific command

// Common solutions:
// - Verify command module import
// - Check command registration timing
// - Ensure proper module loading order
// - Review startup sequence
```

#### **Permission Denied**
```typescript
// Debug permission issues
const userPermissions = await getUserPermissions(userId);        // Get user permissions
console.log('User permissions:', userPermissions);               // Log permissions
console.log('Required permission:', command.permission);         // Log required permission

// Common solutions:
// - Check user role assignments
// - Verify permission configuration
// - Review permission hierarchy
// - Ensure proper authentication
```

#### **Command Execution Errors**
```typescript
// Debug execution errors
try {
    await slashCommands.run({                                    // Execute command
        command: 'join',
        params: 'general',
        message: messageObject,
        userId: userId,
    });
} catch (error) {
    console.error('Command execution failed:', {                 // Log error details
        command: 'join',
        error: error.message,
        stack: error.stack,
        userId: userId,
    });
    
    // Common solutions:
    // - Check parameter validation
    // - Verify database connectivity
    // - Review error handling
    // - Ensure proper context
}
```

### **Debug Mode**
Enable detailed logging for troubleshooting:

```typescript
// Enable debug logging
const debugMode = {
    // Command registration logging
    logCommandRegistration: (command: string, options: any) => {
        console.log('Command registered:', {
            command,
            options,
            timestamp: new Date().toISOString(),
        });
    },
    
    // Command execution logging
    logCommandExecution: (command: string, params: string, userId: string) => {
        console.log('Command executed:', {
            command,
            params,
            userId,
            timestamp: new Date().toISOString(),
        });
    },
    
    // Permission checking logging
    logPermissionCheck: (userId: string, permission: string, result: boolean) => {
        console.log('Permission check:', {
            userId,
            permission,
            result,
            timestamp: new Date().toISOString(),
        });
    },
    
    // Error logging
    logCommandError: (command: string, error: any, context: any) => {
        console.error('Command error:', {
            command,
            error: error.message,
            context,
            timestamp: new Date().toISOString(),
        });
    },
};
```

## 📖 API Reference

### **Core Functions**
- `slashCommands.add()`: Register new slash command
- `slashCommands.run()`: Execute slash command
- `slashCommands.getPreviews()`: Generate command previews
- `slashCommands.executePreview()`: Execute preview action

### **Command Options**
- `command`: Command identifier
- `callback`: Server-side execution function
- `options`: Command metadata and configuration
- `result`: Client-side result handler
- `providesPreview`: Preview functionality flag
- `permission`: Required permissions

### **Available Commands**
- **Room Management**: `/join`, `/create`, `/invite`, `/inviteall`, `/kick`, `/leave`, `/archive`, `/unarchive`, `/hide`, `/open`
- **Messaging**: `/msg`, `/me`, `/topic`, `/announcement`
- **User Management**: `/status`, `/mute`
- **Utility**: `/help`, `/asciiarts` (lenny, shrug, tableflip, gimme, unflip, etc.)

## 🚀 Future Enhancements

### **Planned Features**
- **Advanced previews**: Rich preview content and interactions
- **Command chaining**: Execute multiple commands in sequence
- **Custom parameters**: Dynamic parameter validation and suggestions
- **Performance optimization**: Command caching and optimization

### **Integration Improvements**
- **External services**: Integration with third-party services
- **Workflow automation**: Automated command sequences
- **Analytics dashboard**: Comprehensive usage analytics
- **Developer tools**: Enhanced debugging and development support

---

*The Rocket.Chat slash command system provides a powerful and extensible framework for user interactions, enabling efficient room management, messaging, and utility operations through intuitive text-based commands with comprehensive permission control and error handling.* 