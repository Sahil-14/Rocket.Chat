# Authorization Module Documentation

## Overview
The **Authorization** module implements Rocket.Chat's comprehensive Role-Based Access Control (RBAC) system, managing user permissions, roles, and access control across all features and resources. This module provides fine-grained security controls that determine what actions users can perform and what resources they can access.

## 🏗️ **Architecture & Structure**

### **Core Concepts**
Supports role or permission based authorization, and defines the association between them:

```
User ←→ Role ←→ Permission
```

- **Users** are assigned to one or more **Roles**
- **Roles** are granted specific **Permissions**  
- **Permissions** define what actions can be performed

This package depends on alanning:roles for the role/user association, while the role/permission association is handled internally.

### **Permission vs Role Checks (Best Practices)**

```javascript
// ✅ PREFERRED: Permission-based checks (flexible)
if (hasPermission(userId, 'edit-message')) {
    // Action is loosely associated to role via permission
    // Can be revoked at runtime by removing permission from role
}

// ⚠️ DISCOURAGED: Role-based checks (rigid)  
if (hasRole(userId, 'admin')) {
    // Action is statically associated with the role
    // Requires code changes to modify authorization
}
```

Authorization checks can be done based on a role or permission. However, permission based checks are preferred because they loosely associate an action with a role.

## 🔧 **Server-Side Components (`/server/`)**

### **Core Authorization Functions (`/functions/`)**
- **`hasPermission.ts`** - Core permission validation functions
  - `hasPermissionAsync()` - Single permission check
  - `hasAllPermissionAsync()` - Multiple permission validation  
  - `hasAtLeastOnePermissionAsync()` - Partial permission validation

### **Method Handlers (`/methods/`)**
- **Permission Management**: Server-side permission assignment and revocation
- **Role Administration**: Role creation, modification, and deletion
- **Scope Management**: Room and global permission scoping

## 🖥️ **Client-Side Components (`/client/`)**

### **Permission Validation (`/client/`)**
- **`hasPermission.ts`** - Client-side permission checking with reactive updates
- **`hasRole.ts`** - Role-based authorization helpers
- **Real-time Synchronization**: Reactive permission state management

## 📚 **Shared Libraries (`/lib/`)**

### **Authorization Utilities (`/lib/`)**
- **`AuthorizationUtils.ts`** - Core authorization utility functions
- **Permission Restriction Logic**: Role-based permission filtering
- **Scope Resolution**: Permission inheritance and scope handling

## 🔐 **Permission Scoping System**

### **Global vs Room-Scoped Permissions**

```javascript
// Global scope - applies everywhere
hasPermission(userId, 'create-channels'); // Can create channels anywhere

// Room scope - applies to specific room  
hasPermission(userId, 'edit-message', roomId); // Can edit messages in this room

// Scope inheritance - global permissions override room permissions
```

### **Scope Hierarchy**
1. **Global Scope**: Permissions apply system-wide
2. **Room Scope**: Permissions apply to specific rooms/channels
3. **Inherited Scope**: Global permissions take precedence over room permissions

## 🚀 **Usage Examples**

### **Role Assignment**
```javascript
// Assign user to admin role. Permissions scoped globally
RocketChat.authz.addUserRoles(userId, ['admin'])

// Assign user to moderator role. Permissions scoped to specified room
// User can moderate (e.g. edit channel name, delete private group message) 
// for only one room specified by the roomId
RocketChat.authz.addUserRoles(userId, ['moderator'], roomId)
```

### **Permission Checking**
```javascript
// Check if user can modify message for any room
RocketChat.authz.hasPermission(userId, 'edit-message')

// Check if user can modify message for the specified room
// Also returns true if user has 'edit-message' at global scope
RocketChat.authz.hasPermission(userId, 'edit-message', roomId)
```

### **Server-Side Implementation**
```typescript
// Single permission validation
export const hasPermissionAsync = async (
    userId: IUser['_id'], 
    permissionId: IPermission['_id'], 
    scope?: IRoom['_id']
): Promise<boolean> => Authorization.hasPermission(userId, permissionId, scope);

// Multiple permissions (ALL required)
export const hasAllPermissionAsync = async (
    userId: IUser['_id'],
    permissions: IPermission['_id'][],
    scope?: IRoom['_id']  
): Promise<boolean> => Authorization.hasAllPermission(userId, permissions, scope);
```

### **Client-Side Usage**
```javascript
// In a React component - reactive permission checks
const MessageActions = ({ message, room }) => {
    const canEdit = hasPermission('edit-message', room._id);
    const canDelete = hasPermission('delete-message', room._id);
    
    return (
        <div>
            {canEdit && <button onClick={() => editMessage(message)}>Edit</button>}
            {canDelete && <button onClick={() => deleteMessage(message)}>Delete</button>}
        </div>
    );
};
```

## 🛡️ **Security Considerations**

### **Permission Inheritance Rules**
- **Global permissions ALWAYS override room permissions**
- If user has global 'edit-message', they can edit in ALL rooms
- Even if room-specific permission is not granted

### **Cache Readiness**
```javascript
// Always verify cache is ready before permission checks
if (!Models.AuthzCachedCollection.ready.get()) {
    return false; // Cache not ready, deny access
}
```

## 📝 **Important Notes**

1. **Static Role Definitions**: Roles are statically defined. UI needs to be implemented to dynamically assign permission(s) to a Role

2. **Core Role Identifiers**: 'admin', 'moderator', 'user' role identifiers should NOT be changed (unless you update the associated code) because they are referenced when creating users and creating rooms.

3. **Permission Scope Behavior**: 
   - **Global scope**: Role with edit-message with GLOBAL scope can edit ANY message regardless of room type
   - **Room scope**: Role with edit-message with room scope can only edit messages for that specific room  
   - The global scope is associated with the admin role while "room-scoped" permission is assigned to room "moderator" (room creator)
   - For middle ground permissions (edit for only channel/group/direct), create individual permissions: edit-c-message, edit-p-message, edit-d-message

## 🔍 **Built-in System Roles**

### **Administrative Roles**
- **`admin`**: System administrator with full access (Users scope)
- **`leader`**: Team leader with limited admin access (Users scope)

### **Moderator Roles**  
- **`moderator`**: Room moderator with message/user management (Subscriptions scope)
- **`owner`**: Room owner with full room control (Subscriptions scope)

### **User Roles**
- **`user`**: Standard user with basic permissions (Users scope)
- **`bot`**: Bot account with automated access (Users scope)
- **`guest`**: Limited guest access (Users scope)

## 🚨 **Best Practices**

### **✅ Do:**
- Use permission-based checks for flexible authorization
- Always validate server-side for critical actions
- Specify scope for room-specific actions
- Check cache readiness before permission validation

### **❌ Don't:**
- Use direct role checks in business logic
- Rely only on client-side authorization
- Ignore scope in permission checks
- Assume permissions without cache validation

---

*This authorization module provides the security foundation that controls access to all features and resources within Rocket.Chat, ensuring that users can only perform actions and access content appropriate to their assigned roles and permissions.*
