# Portals Module Documentation

## Overview
The `portals` folder contains React portal components for Rocket.Chat's client-side application. These portals provide a way to render components outside their normal DOM hierarchy, enabling overlay components like tooltips and video conference popups to be rendered at the document root level.

## Role and Purpose
- **Primary Role**: Provides portal functionality for overlay components
- **Purpose**: Enables components to render outside their parent DOM hierarchy
- **Integration**: Works with the UI system to provide overlay and popup functionality

## Folder Structure

```
portals/
├── TooltipPortal.tsx
└── VideoConfPopupPortal.tsx
```

## Key Components

### 1. Tooltip Portal (`TooltipPortal.tsx`)
**Purpose**: Provides portal functionality for tooltip components

**Key Features**:
- **Portal Rendering**: Renders tooltips at document root level
- **Anchor System**: Uses anchor portal system for positioning
- **Isolation**: Isolates tooltips from parent DOM hierarchy
- **Z-index Management**: Ensures tooltips appear above other content

**Implementation**:
```typescript
const TooltipPortal = ({ children }: TooltipPortalProps) => {
  return <AnchorPortal id="tooltip-root">{children}</AnchorPortal>;
};
```

**Features**:
- **Consistent Rendering**: Ensures tooltips render consistently across the app
- **Positioning**: Proper positioning relative to trigger elements
- **Accessibility**: Maintains accessibility for screen readers
- **Performance**: Optimized rendering for multiple tooltips

### 2. Video Conference Popup Portal (`VideoConfPopupPortal.tsx`)
**Purpose**: Provides portal functionality for video conference popup components

**Key Features**:
- **Video Conference UI**: Handles video conference popup rendering
- **Portal System**: Uses portal system for overlay functionality
- **Modal Behavior**: Provides modal-like behavior for video popups
- **Event Handling**: Manages video conference events and interactions

**Implementation**:
```typescript
const VideoConfPortal = ({ children }: VideoConfPortalProps): ReactElement => {
  return <AnchorPortal id="video-conf-root">{children}</AnchorPortal>;
};
```

**Features**:
- **Video Integration**: Seamless video conference integration
- **Popup Management**: Manages video conference popup lifecycle
- **Responsive Design**: Adapts to different screen sizes
- **User Experience**: Provides smooth video conference experience

## Core Functionality

### Portal System
- **DOM Hierarchy**: Renders components outside normal DOM hierarchy
- **Anchor Points**: Uses specific anchor points for portal rendering
- **Event Propagation**: Maintains proper event propagation
- **Focus Management**: Handles focus and accessibility

### Overlay Management
- **Z-index Control**: Manages z-index for proper layering
- **Backdrop Handling**: Manages backdrop and overlay behavior
- **Click Outside**: Handles click outside functionality
- **Escape Key**: Handles escape key for closing overlays

### Component Isolation
- **CSS Isolation**: Prevents CSS conflicts with parent components
- **Event Isolation**: Isolates events from parent components
- **State Isolation**: Maintains component state isolation
- **Styling**: Independent styling for portal components

## Technical Implementation

### Portal Architecture
```typescript
// Portal rendering flow
Component → Portal → AnchorPortal → Document Root → Rendered Content
```

### Anchor Portal System
```typescript
// Uses AnchorPortal from @rocket.chat/ui-client
<AnchorPortal id="unique-anchor-id">
  {children}
</AnchorPortal>
```

### Integration Points
- **UI Client**: Integration with @rocket.chat/ui-client
- **React System**: Integration with React portal system
- **Event System**: Integration with global event handling
- **Accessibility**: Integration with accessibility features

## Usage Examples

### Tooltip Portal Usage
```typescript
import TooltipPortal from '../portals/TooltipPortal';

const MyTooltip = ({ content, children }) => {
  const [isVisible, setIsVisible] = useState(false);
  
  return (
    <div>
      <div 
        onMouseEnter={() => setIsVisible(true)}
        onMouseLeave={() => setIsVisible(false)}
      >
        {children}
      </div>
      {isVisible && (
        <TooltipPortal>
          <div className="tooltip">
            {content}
          </div>
        </TooltipPortal>
      )}
    </div>
  );
};
```

### Video Conference Portal Usage
```typescript
import VideoConfPopupPortal from '../portals/VideoConfPopupPortal';

const VideoConferencePopup = ({ isOpen, onClose, conference }) => {
  if (!isOpen) return null;
  
  return (
    <VideoConfPopupPortal>
      <div className="video-conf-popup">
        <div className="video-conf-header">
          <h3>{conference.title}</h3>
          <button onClick={onClose}>Close</button>
        </div>
        <div className="video-conf-content">
          <VideoConferenceComponent conference={conference} />
        </div>
      </div>
    </VideoConfPopupPortal>
  );
};
```

### Custom Portal Creation
```typescript
import { AnchorPortal } from '@rocket.chat/ui-client';
import { memo } from 'react';

const CustomPortal = ({ children, anchorId }) => {
  return <AnchorPortal id={anchorId}>{children}</AnchorPortal>;
};

export default memo(CustomPortal);
```

### Portal with Backdrop
```typescript
import TooltipPortal from '../portals/TooltipPortal';

const ModalWithPortal = ({ isOpen, onClose, children }) => {
  if (!isOpen) return null;
  
  return (
    <TooltipPortal>
      <div className="modal-backdrop" onClick={onClose}>
        <div className="modal-content" onClick={e => e.stopPropagation()}>
          {children}
        </div>
      </div>
    </TooltipPortal>
  );
};
```

## Best Practices

### Portal Usage
- **Single Responsibility**: Use each portal for its specific purpose
- **Memory Management**: Properly clean up portal components
- **Event Handling**: Handle events appropriately in portal context
- **Accessibility**: Maintain accessibility in portal components

### Performance
- **Memoization**: Use React.memo for portal components
- **Conditional Rendering**: Only render portals when needed
- **Cleanup**: Proper cleanup on component unmount
- **Event Listeners**: Manage event listeners efficiently

### Styling
- **CSS Scope**: Ensure CSS doesn't leak between portals
- **Z-index**: Manage z-index layers appropriately
- **Responsive**: Make portal content responsive
- **Theme**: Respect theme settings in portal components

## Dependencies
- `@rocket.chat/ui-client`: AnchorPortal component
- `react`: Core React functionality for portals
- `react-dom`: React DOM utilities

## Error Handling
- **Portal Failures**: Handle portal rendering failures
- **Anchor Missing**: Handle missing anchor elements
- **Event Errors**: Handle event propagation errors
- **Cleanup Errors**: Handle cleanup failures

## Security Considerations
- **XSS Prevention**: Prevent XSS in portal content
- **Event Security**: Secure event handling in portals
- **Content Validation**: Validate portal content
- **Access Control**: Control access to portal functionality

## Performance Considerations
- **Rendering**: Efficient portal rendering
- **Memory**: Memory management for portal components
- **Event Handling**: Efficient event handling
- **DOM Updates**: Minimize DOM updates in portals

## Future Enhancements
- **Advanced Positioning**: More sophisticated positioning system
- **Animation Support**: Enhanced animation capabilities
- **Multiple Anchors**: Support for multiple anchor points
- **Portal Manager**: Centralized portal management system
- **Accessibility**: Enhanced accessibility features