# UI Message Module Documentation

## Overview
The **UI Message** module provides Rocket.Chat's frontend message rendering system, handling message composition, formatting, UI interactions, and visual presentation. This module includes the message composer API, formatting tools, action management, and integration with Rocket.Chat's UiKit system for interactive message elements and app integrations.

## 🏗️ **Architecture & Structure**

### **Client-Side Components (`/client/`)**

#### **Core UI Components**
- **`ActionManager.ts`** - UiKit action management and interaction handling (314 lines)
- **`findParentMessage.ts`** - Thread parent message resolution (42 lines)
- **`UiKitTriggerTimeoutError.ts`** - Timeout error handling for UiKit actions (8 lines)

#### **Message Composition System (`/messageBox/`)**
- **`createComposerAPI.ts`** - Core composer API and functionality (348 lines)
- **`messageBoxFormatting.ts`** - Text formatting tools and buttons (107 lines)
- **`AddLinkComposerActionModal.tsx`** - Link insertion modal component (64 lines)
- **`limitQuoteChain.ts`** - Quote chain limitation logic (39 lines)

---

## 🎨 **Message Composer System**

### **1. Composer API (`createComposerAPI.ts`)**

#### **Core Composer Interface**
```typescript
import type { IMessage } from '@rocket.chat/core-typings';
import { Emitter } from '@rocket.chat/emitter';
import { Accounts } from 'meteor/accounts-base';

export const createComposerAPI = (
    input: HTMLTextAreaElement, 
    storageID: string, 
    quoteChainLimit: number
): ComposerAPI => {
    // Event system for composer state changes
    const emitter = new Emitter<{
        quotedMessagesUpdate: void;
        editing: void;
        recording: void;
        recordingVideo: void;
        formatting: void;
        microphoneDenied: void;
    }>();

    let _quotedMessages: IMessage[] = [];

    // Persistent storage for draft messages
    const persist = withDebouncing({ wait: 300 })(() => {
        if (input.value) {
            Accounts.storageLocation.setItem(storageID, input.value);
            return;
        }
        Accounts.storageLocation.removeItem(storageID);
    });

    // Auto-save on input
    input.addEventListener('input', persist);
```

#### **Text Manipulation Functions**
```typescript
    // Set text with optional selection control
    const setText = (
        text: string,
        {
            selection,
            skipFocus,
        }: {
            selection?: 
                | { readonly start?: number; readonly end?: number }
                | ((previous: { readonly start: number; readonly end: number }) => { readonly start?: number; readonly end?: number });
            skipFocus?: boolean;
        } = {},
    ): void => {
        !skipFocus && focus();

        const { selectionStart, selectionEnd } = input;
        const textAreaTxt = input.value;

        // Handle dynamic selection calculation
        if (typeof selection === 'function') {
            selection = selection({ start: selectionStart, end: selectionEnd });
        }

        if (selection) {
            // Use execCommand for better browser compatibility
            if (!document.execCommand?.('insertText', false, text)) {
                // Fallback for browsers that don't support execCommand
                input.value = textAreaTxt.substring(0, selectionStart) + text + textAreaTxt.substring(selectionStart);
                !skipFocus && focus();
            }
            input.setSelectionRange(selection.start ?? 0, selection.end ?? text.length);
        }

        if (!selection) {
            input.value = text;
        }

        // Trigger React events
        triggerEvent(input, 'input');
        triggerEvent(input, 'change');

        !skipFocus && focus();
    };

    // Insert text at current cursor position
    const insertText = (text: string): void => {
        setText(text, {
            selection: ({ start, end }) => ({
                start: start + text.length,
                end: end + text.length,
            }),
        });
    };

    // Clear composer content
    const clear = (): void => {
        setText('');
    };

    // Focus composer input
    const focus = (): void => {
        input.focus();
    };
```

#### **Quote Management System**
```typescript
    // Quote a message in the composer
    const quoteMessage = async (message: IMessage): Promise<void> => {
        _quotedMessages = [
            ..._quotedMessages.filter((_message) => _message._id !== message._id), 
            limitQuoteChain(message, quoteChainLimit)
        ];
        notifyQuotedMessagesUpdate();
        input.focus();
    };

    // Remove quoted message
    const dismissQuotedMessage = async (mid: IMessage['_id']): Promise<void> => {
        _quotedMessages = _quotedMessages.filter((message) => message._id !== mid);
        notifyQuotedMessagesUpdate();
    };

    // Clear all quoted messages
    const dismissAllQuotedMessages = async (): Promise<void> => {
        _quotedMessages = [];
        notifyQuotedMessagesUpdate();
    };

    // Quoted messages accessor
    const quotedMessages = {
        get: () => _quotedMessages,
        dismiss: dismissQuotedMessage,
        dismissAll: dismissAllQuotedMessages,
    };
```

#### **Composer State Management**
```typescript
    // Get current text content
    const getText = (): string => input.value;

    // Get current cursor selection
    const getSelection = (): { start: number; end: number } => ({
        start: input.selectionStart,
        end: input.selectionEnd,
    });

    // Set cursor position
    const setCursor = (position: number): void => {
        input.setSelectionRange(position, position);
    };

    // Set cursor to end of text
    const setCursorToEnd = (): void => {
        const position = input.value.length;
        input.setSelectionRange(position, position);
    };

    // Replace text in selection
    const replaceText = (text: string, selection?: { start: number; end: number }): void => {
        const sel = selection || getSelection();
        const before = input.value.substring(0, sel.start);
        const after = input.value.substring(sel.end);
        
        input.value = before + text + after;
        
        // Update cursor position
        const newPosition = sel.start + text.length;
        input.setSelectionRange(newPosition, newPosition);
        
        triggerEvent(input, 'input');
    };

    // Get text in selection
    const getTextInSelection = (selection?: { start: number; end: number }): string => {
        const sel = selection || getSelection();
        return input.value.substring(sel.start, sel.end);
    };
```

### **2. Message Formatting System (`messageBoxFormatting.ts`)**

#### **Formatting Button Definitions**
```typescript
export const formattingButtons: ReadonlyArray<FormattingButton> = [
    // Basic text formatting
    {
        label: 'Bold',
        icon: 'bold',
        pattern: '*{{text}}*',
        command: 'b',
    },
    {
        label: 'Italic',
        icon: 'italic',
        pattern: '_{{text}}_',
        command: 'i',
    },
    {
        label: 'Strikethrough',
        icon: 'strike',
        pattern: '~{{text}}~',
    },
    {
        label: 'Inline_code',
        icon: 'code',
        pattern: '`{{text}}`',
    },
    {
        label: 'Multi_line_code',
        icon: 'multiline',
        pattern: '```\n{{text}}\n``` ',
    },

    // Interactive formatting
    {
        label: 'Link',
        icon: 'link',
        prompt: (composerApi: ComposerAPI) => {
            const { selection } = composerApi;
            const selectedText = composerApi.substring(selection.start, selection.end);

            const onClose = () => {
                imperativeModal.close();
                composerApi.focus();
            };

            const onConfirm = (url: string, text: string) => {
                // Handle React rendering synchronization
                flushSync(() => {
                    onClose();
                });
                flushSync(() => {
                    composerApi.replaceText(`[${text}](${url})`, selection);
                    composerApi.setCursorToEnd();
                });
            };

            imperativeModal.open({ 
                component: AddLinkComposerActionModal, 
                props: { onConfirm, selectedText, onClose } 
            });
        },
    },

    // Math formatting (conditional)
    {
        label: 'KaTeX' as TranslationKey,
        icon: 'katex',
        text: () => {
            if (!settings.get('Katex_Enabled')) {
                return;
            }
            if (settings.get('Katex_Dollar_Syntax')) {
                return '$$KaTeX$$';
            }
            if (settings.get('Katex_Parenthesis_Syntax')) {
                return '\\[KaTeX\\]';
            }
        },
        link: 'https://khan.github.io/KaTeX/function-support.html',
        condition: () => settings.get('Katex_Enabled'),
    },
] as const;
```

#### **Formatting Application Logic**
```typescript
// Apply formatting to selected text or cursor position
export const applyFormatting = (
    composerApi: ComposerAPI, 
    button: FormattingButton
): void => {
    const { selection } = composerApi;
    const selectedText = composerApi.getTextInSelection(selection);

    // Handle different button types
    if ('pattern' in button) {
        // Pattern-based formatting
        const formattedText = button.pattern.replace('{{text}}', selectedText || button.label);
        composerApi.replaceText(formattedText, selection);
        
        // Position cursor appropriately
        if (!selectedText) {
            const patternStart = button.pattern.indexOf('{{text}}');
            if (patternStart > -1) {
                const cursorPosition = selection.start + patternStart;
                composerApi.setCursor(cursorPosition);
            }
        }
    } else if ('text' in button && typeof button.text === 'function') {
        // Dynamic text insertion
        const text = button.text();
        if (text) {
            composerApi.replaceText(text, selection);
        }
    } else if ('prompt' in button) {
        // Interactive formatting with modal
        button.prompt(composerApi);
    }
};

// Keyboard shortcut handling
export const handleFormattingShortcut = (
    event: KeyboardEvent, 
    composerApi: ComposerAPI
): boolean => {
    const { ctrlKey, metaKey, key } = event;
    const modifier = ctrlKey || metaKey;

    if (!modifier) return false;

    // Find matching command
    const button = formattingButtons.find(btn => 
        'command' in btn && btn.command === key.toLowerCase()
    );

    if (button) {
        event.preventDefault();
        applyFormatting(composerApi, button);
        return true;
    }

    return false;
};
```

---

## ⚡ **Action Management System**

### **1. UiKit Action Manager (`ActionManager.ts`)**

#### **Action Manager Core**
```typescript
export class ActionManager implements IActionManager {
    protected static TRIGGER_TIMEOUT = 5000;
    protected static TRIGGER_TIMEOUT_ERROR = 'TRIGGER_TIMEOUT_ERROR';

    protected events = new Emitter<{ busy: { busy: boolean }; [viewId: string]: any }>();
    protected appIdByTriggerId = new Map<string, string | undefined>();
    protected viewInstances = new Map<string, {
        payload?: { view: UiKit.ContextualBarView };
        close: () => void;
    }>();

    public constructor(protected router: ContextType<typeof RouterContext>) {}

    // Generate trigger ID for app interactions
    public generateTriggerId(appId: string | undefined): string {
        const triggerId = Random.id();
        this.appIdByTriggerId.set(triggerId, appId);
        
        // Auto-cleanup after timeout
        setTimeout(() => this.invalidateTriggerId(triggerId), ActionManager.TRIGGER_TIMEOUT);
        
        return triggerId;
    }

    // Emit user interaction to server
    public async emitInteraction(
        appId: string, 
        userInteraction: DistributiveOmit<UiKit.UserInteraction, 'triggerId'>
    ) {
        const triggerId = this.generateTriggerId(appId);

        return this.runWithTimeout(
            async () => {
                const { type, actionId, payload, viewId, mid, rid, tmid } = userInteraction;

                const result = await sdk.call('apps/ui-interaction', {
                    type,
                    actionId,
                    payload,
                    viewId,
                    mid,
                    rid,
                    tmid,
                    triggerId,
                    appId,
                });

                return result;
            },
            { triggerId, appId, viewId: userInteraction.viewId }
        );
    }
```

#### **Server Interaction Handling**
```typescript
    // Handle server responses to UI interactions
    public handleServerInteraction(interaction: UiKit.ServerInteraction): UiKit.ServerInteraction['type'] | undefined {
        const { triggerId } = interaction;
        const appId = this.invalidateTriggerId(triggerId);
        
        if (!appId) {
            return;
        }

        switch (interaction.type) {
            case 'errors': {
                const { type, triggerId, viewId, appId, errors } = interaction;
                this.events.emit(interaction.viewId, {
                    type,
                    triggerId,
                    viewId,
                    appId,
                    errors,
                });
                break;
            }

            case 'modal.open': {
                const { view } = interaction;
                this.openModal(view);
                break;
            }

            case 'modal.update':
            case 'contextual_bar.update': {
                const { type, triggerId, appId, view } = interaction;
                this.events.emit(view.id, {
                    type,
                    triggerId,
                    viewId: view.id,
                    appId,
                    view,
                });
                break;
            }

            case 'modal.close': {
                // Handle modal close
                break;
            }

            case 'banner.open': {
                const { type, triggerId, ...view } = interaction;
                this.openBanner(view);
                break;
            }

            case 'contextual_bar.open': {
                const { view } = interaction;
                this.openContextualBar(view);
                break;
            }

            case 'contextual_bar.close': {
                const { view } = interaction;
                this.disposeView(view.id);
                break;
            }

            default:
                exhaustiveCheck(interaction);
        }

        return interaction.type;
    }
```

#### **Modal and UI Management**
```typescript
    // Open UiKit modal
    protected openModal(view: UiKit.ModalView): void {
        const instance = {
            close: imperativeModal.open({
                component: UiKitModal,
                props: {
                    initialView: view,
                },
            }),
        };

        this.viewInstances.set(view.id, instance);
    }

    // Open banner notification
    protected openBanner(view: UiKit.BannerView): void {
        banners.open({
            ...view,
            onAction: async (action) => {
                await this.emitInteraction(view.appId, {
                    type: 'banner.interaction',
                    actionId: action.actionId,
                    payload: action.payload,
                    viewId: view.viewId,
                });
            },
        });

        this.viewInstances.set(view.viewId, {
            close: () => banners.closeById(view.viewId),
        });
    }

    // Open contextual bar
    protected openContextualBar(view: UiKit.ContextualBarView): void {
        const { router } = this;

        if (!router) {
            throw new Error('Router is not available');
        }

        const instance = {
            payload: { view },
            close: router.navigate({
                name: router.getRouteName(),
                params: { ...router.getRouteParameters(), tab: 'room-info' },
            }),
        };

        this.viewInstances.set(view.id, instance);
    }

    // Cleanup view instance
    protected disposeView(viewId: string): void {
        const instance = this.viewInstances.get(viewId);
        
        if (instance) {
            instance.close();
            this.viewInstances.delete(viewId);
        }
    }
```

---

## 🔍 **Message Resolution and Threading**

### **1. Parent Message Resolution (`findParentMessage.ts`)**

#### **Efficient Parent Message Lookup**
```typescript
export const findParentMessage = (() => {
    const waiting: string[] = [];
    let resolve: (resolved: IMessage[] | PromiseLike<IMessage[]>) => void;
    let pending = new Promise<IMessage[]>((r) => {
        resolve = r;
    });

    // Debounced batch fetching for better performance
    const getMessages = withDebouncing({ wait: 500 })(async () => {
        const _tmp = [...waiting];
        waiting.length = 0;
        resolve(callWithErrorHandling('getMessages', _tmp));
        pending = new Promise<IMessage[]>((r) => {
            resolve = r;
        });
    });

    const get = async (tmid: IMessage['_id']) => {
        void getMessages();
        const messages = await pending;
        return messages.find(({ _id }) => _id === tmid);
    };

    return async (tmid: IMessage['_id']) => {
        // Check local cache first
        const message = Messages.state.get(tmid);

        if (message) {
            return message;
        }

        // Queue for batch fetching
        if (waiting.indexOf(tmid) === -1) {
            waiting.push(tmid);
        }
        
        return get(tmid);
    };
})();
```

### **2. Quote Chain Limitation (`limitQuoteChain.ts`)**

#### **Prevent Infinite Quote Chains**
```typescript
export const limitQuoteChain = (message: IMessage, limit: number): IMessage => {
    // Count current quote depth
    const getQuoteDepth = (msg: IMessage): number => {
        if (!msg.attachments) return 0;
        
        let maxDepth = 0;
        msg.attachments.forEach(attachment => {
            if (attachment.message_link) {
                // This is a quote attachment
                maxDepth = Math.max(maxDepth, 1 + (attachment.quoteDepth || 0));
            }
        });
        
        return maxDepth;
    };

    const currentDepth = getQuoteDepth(message);
    
    if (currentDepth >= limit) {
        // Remove nested quotes if limit exceeded
        return {
            ...message,
            attachments: message.attachments?.filter(attachment => 
                !attachment.message_link
            ) || []
        };
    }

    // Mark quote depth for future limitation
    if (message.attachments) {
        message.attachments = message.attachments.map(attachment => {
            if (attachment.message_link) {
                return {
                    ...attachment,
                    quoteDepth: currentDepth
                };
            }
            return attachment;
        });
    }

    return message;
};
```

---

## 🎯 **Integration Examples**

### **1. Custom Formatting Button**

```typescript
// Add custom formatting button
const customButton: FormattingButton = {
    label: 'Spoiler',
    icon: 'eye-off',
    pattern: '||{{text}}||',
    condition: () => settings.get('Enable_Spoiler_Messages'),
};

// Register with formatting system
export const extendedFormattingButtons = [
    ...formattingButtons,
    customButton
];

// Apply custom formatting
const applySpoilerFormatting = (composerApi: ComposerAPI) => {
    const selection = composerApi.getSelection();
    const selectedText = composerApi.getTextInSelection(selection);
    
    const spoilerText = `||${selectedText || 'spoiler text'}||`;
    composerApi.replaceText(spoilerText, selection);
    
    // Position cursor inside spoiler tags if no text was selected
    if (!selectedText) {
        const cursorPos = selection.start + 2; // After ||
        composerApi.setCursor(cursorPos);
    }
};
```

### **2. Custom UiKit Action Handler**

```typescript
// Register custom action handler
export class CustomActionHandler {
    private actionManager: ActionManager;

    constructor(actionManager: ActionManager) {
        this.actionManager = actionManager;
        this.registerHandlers();
    }

    private registerHandlers(): void {
        // Handle custom button actions
        this.actionManager.on('custom-action', async (data) => {
            try {
                await this.handleCustomAction(data);
            } catch (error) {
                dispatchToastMessage({
                    type: 'error',
                    message: 'Failed to execute custom action'
                });
            }
        });
    }

    private async handleCustomAction(data: any): Promise<void> {
        const { actionId, payload, appId } = data;

        switch (actionId) {
            case 'send-notification':
                await this.sendCustomNotification(payload);
                break;
            
            case 'update-user-status':
                await this.updateUserStatus(payload);
                break;
            
            default:
                console.warn(`Unknown custom action: ${actionId}`);
        }
    }

    private async sendCustomNotification(payload: any): Promise<void> {
        await sdk.call('custom/sendNotification', {
            message: payload.message,
            type: payload.type || 'info'
        });
    }

    private async updateUserStatus(payload: any): Promise<void> {
        await sdk.call('users.setStatus', {
            status: payload.status,
            message: payload.statusMessage
        });
    }
}
```

### **3. Enhanced Composer with Plugins**

```typescript
// Composer plugin system
export class ComposerPluginManager {
    private plugins: Map<string, ComposerPlugin> = new Map();
    private composerApi: ComposerAPI;

    constructor(composerApi: ComposerAPI) {
        this.composerApi = composerApi;
    }

    // Register composer plugin
    registerPlugin(name: string, plugin: ComposerPlugin): void {
        this.plugins.set(name, plugin);
        
        // Initialize plugin
        if (plugin.init) {
            plugin.init(this.composerApi);
        }
    }

    // Handle text input with plugins
    handleInput(text: string): string {
        let processedText = text;

        this.plugins.forEach(plugin => {
            if (plugin.processInput) {
                processedText = plugin.processInput(processedText, this.composerApi);
            }
        });

        return processedText;
    }

    // Handle keyboard shortcuts
    handleKeyboardShortcut(event: KeyboardEvent): boolean {
        for (const [name, plugin] of this.plugins) {
            if (plugin.handleShortcut && plugin.handleShortcut(event, this.composerApi)) {
                return true; // Shortcut handled
            }
        }
        return false;
    }
}

// Example plugin: Auto-completion
const autoCompletePlugin: ComposerPlugin = {
    init(composerApi: ComposerAPI): void {
        // Setup auto-completion listeners
    },

    processInput(text: string, composerApi: ComposerAPI): string {
        // Handle @mentions, #channels, :emojis: auto-completion
        return this.processAutoComplete(text, composerApi);
    },

    handleShortcut(event: KeyboardEvent, composerApi: ComposerAPI): boolean {
        if (event.key === 'Tab') {
            return this.handleTabCompletion(composerApi);
        }
        return false;
    },

    processAutoComplete(text: string, composerApi: ComposerAPI): string {
        // Auto-completion logic
        const cursor = composerApi.getSelection().start;
        const beforeCursor = text.substring(0, cursor);
        
        // Check for mention pattern
        const mentionMatch = beforeCursor.match(/@(\w+)$/);
        if (mentionMatch) {
            this.showMentionSuggestions(mentionMatch[1], composerApi);
        }
        
        return text;
    }
};
```

---

## ⚡ **Performance Optimizations**

### **1. Debounced Operations**

```typescript
// Efficient input handling with debouncing
const createDebouncedComposer = (input: HTMLTextAreaElement) => {
    // Debounce auto-save
    const debouncedSave = withDebouncing({ wait: 500 })(() => {
        saveComposerDraft(input.value);
    });

    // Debounce typing indicators
    const debouncedTyping = withDebouncing({ wait: 1000 })(() => {
        stopTypingIndicator();
    });

    input.addEventListener('input', () => {
        debouncedSave();
        
        // Show typing indicator
        if (!isTyping) {
            startTypingIndicator();
            isTyping = true;
        }
        
        // Stop typing after delay
        debouncedTyping();
    });
};
```

### **2. Virtual Scrolling for Large Messages**

```typescript
// Virtual scrolling for message lists
export class MessageVirtualScroller {
    private container: HTMLElement;
    private itemHeight: number;
    private bufferSize: number;
    
    constructor(container: HTMLElement, itemHeight: number = 60, bufferSize: number = 5) {
        this.container = container;
        this.itemHeight = itemHeight;
        this.bufferSize = bufferSize;
    }

    render(messages: IMessage[]): void {
        const containerHeight = this.container.clientHeight;
        const scrollTop = this.container.scrollTop;
        
        const startIndex = Math.max(0, Math.floor(scrollTop / this.itemHeight) - this.bufferSize);
        const endIndex = Math.min(
            messages.length,
            Math.ceil((scrollTop + containerHeight) / this.itemHeight) + this.bufferSize
        );

        const visibleMessages = messages.slice(startIndex, endIndex);
        
        // Render only visible messages
        this.renderMessages(visibleMessages, startIndex);
    }

    private renderMessages(messages: IMessage[], startIndex: number): void {
        // Implementation for rendering visible messages only
        const fragment = document.createDocumentFragment();
        
        messages.forEach((message, index) => {
            const messageElement = this.createMessageElement(message);
            messageElement.style.position = 'absolute';
            messageElement.style.top = `${(startIndex + index) * this.itemHeight}px`;
            fragment.appendChild(messageElement);
        });

        // Clear and append
        this.container.innerHTML = '';
        this.container.appendChild(fragment);
    }
}
```

---

## 🚀 **Future Enhancements**

### **1. Advanced Features**
- **Rich Text Editor**: WYSIWYG editing with markdown support
- **Collaborative Editing**: Real-time collaborative message composition
- **Voice Input**: Speech-to-text message composition
- **Smart Suggestions**: AI-powered text completion and suggestions

### **2. Performance Improvements**
- **Message Virtualization**: Virtual scrolling for large message lists
- **Lazy Loading**: On-demand loading of message content and attachments
- **Caching Strategy**: Intelligent caching of rendered message components
- **Bundle Optimization**: Code splitting for message UI components

### **3. Enhanced UX**
- **Gesture Support**: Touch gestures for mobile message interactions
- **Accessibility**: Enhanced screen reader support and keyboard navigation
- **Customization**: User-customizable composer interface and shortcuts
- **Animation**: Smooth transitions and micro-interactions

---

*The UI Message module provides a comprehensive frontend system for message composition, formatting, and interaction, enabling rich, responsive, and accessible messaging experiences across all Rocket.Chat interfaces.*