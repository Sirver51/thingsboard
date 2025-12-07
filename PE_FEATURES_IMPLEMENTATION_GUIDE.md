# ThingsBoard PE Features Implementation Guide

This document outlines the technical implementation requirements for adding Professional Edition (PE) features to the ThingsBoard Community Edition (CE) codebase.

## Table of Contents

1. [Advanced Role-Based Access Control (RBAC)](#1-advanced-role-based-access-control-rbac)
2. [Secrets Storage](#2-secrets-storage)
3. [White-Labeling](#3-white-labeling)
4. [Mail Templates](#4-mail-templates)
5. [Reporting System](#5-reporting-system)
6. [Data Ingestion](#6-data-ingestion)

---

## 1. Advanced Role-Based Access Control (RBAC)

### Overview

The current CE RBAC system uses three hardcoded roles (`SYS_ADMIN`, `TENANT_ADMIN`, `CUSTOMER_USER`) with static permission mappings. The PE RBAC system introduces custom roles, entity groups, user groups, and a hierarchical permission model.

### Current CE Architecture

```
Authority Enum (3 fixed values)
    ├── SYS_ADMIN      → SysAdminPermissions.java (hardcoded)
    ├── TENANT_ADMIN   → TenantAdminPermissions.java (hardcoded)
    └── CUSTOMER_USER  → CustomerUserPermissions.java (hardcoded)
```

**Key Files:**
- `common/data/src/main/java/org/thingsboard/server/common/data/security/Authority.java`
- `application/src/main/java/org/thingsboard/server/service/security/permission/DefaultAccessControlService.java`
- `application/src/main/java/org/thingsboard/server/service/security/permission/TenantAdminPermissions.java`
- `application/src/main/java/org/thingsboard/server/service/security/permission/CustomerUserPermissions.java`

### Target Architecture

```
Role Entity (dynamic, database-stored)
    ├── Generic Roles (recursive scope: Tenant/Customer/Sub-customer)
    └── Group Roles (specific user group → entity group mapping)

Entity Groups
    ├── DeviceGroup, AssetGroup, DashboardGroup, etc.
    └── Ownership model (Tenant or Customer owns each group)

User Groups
    └── Collection of users with shared permissions

Group Permission Entity (GPE)
    └── Links: UserGroup + EntityGroup (optional) + Role

Customer Hierarchy
    └── Parent-child customer relationships (N levels deep)
```

### Database Schema Changes

#### New Tables

```sql
-- Custom roles with permission definitions
CREATE TABLE IF NOT EXISTS role (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(32) NOT NULL,  -- 'GENERIC' or 'GROUP'
    permissions JSONB NOT NULL,  -- Resource → Operations mapping
    description VARCHAR(1024),
    CONSTRAINT role_name_unq UNIQUE (tenant_id, name)
);

-- Entity groups for organizing entities
CREATE TABLE IF NOT EXISTS entity_group (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    owner_id UUID NOT NULL,
    owner_type VARCHAR(32) NOT NULL,  -- 'TENANT' or 'CUSTOMER'
    type VARCHAR(32) NOT NULL,  -- 'DEVICE', 'ASSET', 'DASHBOARD', etc.
    name VARCHAR(255) NOT NULL,
    description VARCHAR(1024),
    configuration JSONB,
    CONSTRAINT entity_group_name_unq UNIQUE (tenant_id, owner_id, type, name)
);

-- Many-to-many: entities belonging to groups
CREATE TABLE IF NOT EXISTS entity_group_entity (
    entity_group_id UUID NOT NULL,
    entity_id UUID NOT NULL,
    created_time BIGINT NOT NULL,
    PRIMARY KEY (entity_group_id, entity_id)
);

-- User groups for organizing users
CREATE TABLE IF NOT EXISTS user_group (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    owner_id UUID NOT NULL,
    owner_type VARCHAR(32) NOT NULL,  -- 'TENANT' or 'CUSTOMER'
    name VARCHAR(255) NOT NULL,
    description VARCHAR(1024),
    CONSTRAINT user_group_name_unq UNIQUE (tenant_id, owner_id, name)
);

-- Many-to-many: users belonging to user groups
CREATE TABLE IF NOT EXISTS user_group_user (
    user_group_id UUID NOT NULL,
    user_id UUID NOT NULL,
    created_time BIGINT NOT NULL,
    PRIMARY KEY (user_group_id, user_id)
);

-- Group Permission Entity (GPE) - links user groups to permissions
CREATE TABLE IF NOT EXISTS group_permission (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    user_group_id UUID NOT NULL,
    role_id UUID NOT NULL,
    entity_group_id UUID,  -- NULL for generic roles
    entity_group_type VARCHAR(32),  -- Required if entity_group_id is NULL (for generic roles)
    is_public BOOLEAN DEFAULT FALSE,
    CONSTRAINT group_permission_unq UNIQUE (user_group_id, role_id, entity_group_id)
);

-- Customer hierarchy support
ALTER TABLE customer ADD COLUMN parent_customer_id UUID;
ALTER TABLE customer ADD CONSTRAINT fk_customer_parent
    FOREIGN KEY (parent_customer_id) REFERENCES customer(id);
```

### New Entity Classes

#### Role Entity

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/role/Role.java`

```java
public class Role extends BaseData<RoleId> implements HasTenantId, HasName {
    private TenantId tenantId;
    private String name;
    private RoleType type;  // GENERIC or GROUP
    private Map<Resource, Set<Operation>> permissions;
    private String description;
}

public enum RoleType {
    GENERIC,  // Applies recursively within scope
    GROUP     // Applies to specific entity group
}
```

#### Entity Group

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/group/EntityGroup.java`

```java
public class EntityGroup extends BaseData<EntityGroupId> implements HasTenantId, HasName {
    private TenantId tenantId;
    private EntityId ownerId;  // TenantId or CustomerId
    private EntityType ownerType;
    private EntityType type;  // DEVICE, ASSET, DASHBOARD, etc.
    private String name;
    private String description;
    private JsonNode configuration;
}
```

#### User Group

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/group/UserGroup.java`

```java
public class UserGroup extends BaseData<UserGroupId> implements HasTenantId, HasName {
    private TenantId tenantId;
    private EntityId ownerId;
    private EntityType ownerType;
    private String name;
    private String description;
}
```

#### Group Permission (GPE)

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/group/GroupPermission.java`

```java
public class GroupPermission extends BaseData<GroupPermissionId> implements HasTenantId {
    private TenantId tenantId;
    private UserGroupId userGroupId;
    private RoleId roleId;
    private EntityGroupId entityGroupId;  // Optional for generic roles
    private EntityType entityGroupType;   // For generic roles without specific group
    private boolean isPublic;
}
```

### New ID Classes

Create in `common/data/src/main/java/org/thingsboard/server/common/data/id/`:

- `RoleId.java`
- `EntityGroupId.java`
- `UserGroupId.java`
- `GroupPermissionId.java`

### Service Layer Changes

#### New Services

**RoleService** (`dao/src/main/java/org/thingsboard/server/dao/role/`)
```java
public interface RoleService {
    Role saveRole(TenantId tenantId, Role role);
    Role findRoleById(TenantId tenantId, RoleId roleId);
    Role findRoleByName(TenantId tenantId, String name);
    PageData<Role> findRolesByTenantId(TenantId tenantId, PageLink pageLink);
    void deleteRole(TenantId tenantId, RoleId roleId);
    List<Role> findDefaultRoles(TenantId tenantId);
}
```

**EntityGroupService** (`dao/src/main/java/org/thingsboard/server/dao/group/`)
```java
public interface EntityGroupService {
    EntityGroup saveEntityGroup(TenantId tenantId, EntityGroup entityGroup);
    EntityGroup findEntityGroupById(TenantId tenantId, EntityGroupId entityGroupId);
    PageData<EntityGroup> findEntityGroupsByTenantIdAndType(TenantId tenantId, EntityType type, PageLink pageLink);
    PageData<EntityGroup> findEntityGroupsByOwner(TenantId tenantId, EntityId ownerId, EntityType type, PageLink pageLink);
    void addEntityToGroup(TenantId tenantId, EntityGroupId groupId, EntityId entityId);
    void removeEntityFromGroup(TenantId tenantId, EntityGroupId groupId, EntityId entityId);
    PageData<EntityId> findEntitiesInGroup(TenantId tenantId, EntityGroupId groupId, PageLink pageLink);
    List<EntityGroup> findEntityGroupsForEntity(TenantId tenantId, EntityId entityId);
    void deleteEntityGroup(TenantId tenantId, EntityGroupId entityGroupId);
}
```

**UserGroupService** (`dao/src/main/java/org/thingsboard/server/dao/group/`)
```java
public interface UserGroupService {
    UserGroup saveUserGroup(TenantId tenantId, UserGroup userGroup);
    UserGroup findUserGroupById(TenantId tenantId, UserGroupId userGroupId);
    PageData<UserGroup> findUserGroupsByTenantId(TenantId tenantId, PageLink pageLink);
    PageData<UserGroup> findUserGroupsByOwner(TenantId tenantId, EntityId ownerId, PageLink pageLink);
    void addUserToGroup(TenantId tenantId, UserGroupId groupId, UserId userId);
    void removeUserFromGroup(TenantId tenantId, UserGroupId groupId, UserId userId);
    List<UserGroup> findUserGroupsForUser(TenantId tenantId, UserId userId);
    PageData<User> findUsersInGroup(TenantId tenantId, UserGroupId groupId, PageLink pageLink);
    void deleteUserGroup(TenantId tenantId, UserGroupId userGroupId);
}
```

**GroupPermissionService** (`dao/src/main/java/org/thingsboard/server/dao/group/`)
```java
public interface GroupPermissionService {
    GroupPermission saveGroupPermission(TenantId tenantId, GroupPermission groupPermission);
    GroupPermission findGroupPermissionById(TenantId tenantId, GroupPermissionId groupPermissionId);
    List<GroupPermission> findGroupPermissionsByUserGroupId(TenantId tenantId, UserGroupId userGroupId);
    List<GroupPermission> findGroupPermissionsByEntityGroupId(TenantId tenantId, EntityGroupId entityGroupId);
    List<GroupPermission> findGroupPermissionsByRoleId(TenantId tenantId, RoleId roleId);
    void deleteGroupPermission(TenantId tenantId, GroupPermissionId groupPermissionId);
}
```

#### Permission Evaluation Changes

**File:** `application/src/main/java/org/thingsboard/server/service/security/permission/DefaultAccessControlService.java`

The permission evaluation logic must be rewritten to:

1. Get all user groups for the current user
2. For each user group, retrieve associated GPEs
3. For generic roles, check if operation is allowed on resource type
4. For group roles, verify entity belongs to the entity group
5. Walk customer hierarchy for inherited permissions
6. Cache results for performance

```java
public class DefaultAccessControlService implements AccessControlService {

    @Override
    public void checkPermission(SecurityUser user, Resource resource,
                                Operation operation, EntityId entityId,
                                HasTenantId entity) throws ThingsboardException {

        // 1. Check legacy Authority-based permissions (backward compatibility)
        if (checkLegacyPermission(user, resource, operation, entityId, entity)) {
            return;
        }

        // 2. Get user's group memberships
        List<UserGroup> userGroups = userGroupService.findUserGroupsForUser(
            user.getTenantId(), user.getId());

        // 3. For each group, check GPEs
        for (UserGroup userGroup : userGroups) {
            List<GroupPermission> gpes = groupPermissionService
                .findGroupPermissionsByUserGroupId(user.getTenantId(), userGroup.getId());

            for (GroupPermission gpe : gpes) {
                Role role = roleService.findRoleById(user.getTenantId(), gpe.getRoleId());

                if (role.getType() == RoleType.GENERIC) {
                    // Generic role - check resource/operation directly
                    if (roleAllowsOperation(role, resource, operation)) {
                        if (checkScopeAccess(user, entity, gpe)) {
                            return; // Permission granted
                        }
                    }
                } else {
                    // Group role - check entity membership
                    if (gpe.getEntityGroupId() != null && entityId != null) {
                        if (entityBelongsToGroup(entityId, gpe.getEntityGroupId())) {
                            if (roleAllowsOperation(role, resource, operation)) {
                                return; // Permission granted
                            }
                        }
                    }
                }
            }
        }

        // 4. Check parent customer permissions (hierarchy)
        if (user.getCustomerId() != null && !user.getCustomerId().isNullUid()) {
            if (checkParentCustomerPermissions(user, resource, operation, entityId, entity)) {
                return;
            }
        }

        throw new ThingsboardException("Permission denied", ThingsboardErrorCode.PERMISSION_DENIED);
    }
}
```

### REST API Controllers

#### RoleController

**File:** `application/src/main/java/org/thingsboard/server/controller/RoleController.java`

```java
@RestController
@RequestMapping("/api")
public class RoleController extends BaseController {

    @PostMapping("/role")
    @PreAuthorize("hasAnyAuthority('SYS_ADMIN', 'TENANT_ADMIN')")
    public Role saveRole(@RequestBody Role role);

    @GetMapping("/role/{roleId}")
    @PreAuthorize("hasAnyAuthority('SYS_ADMIN', 'TENANT_ADMIN')")
    public Role getRoleById(@PathVariable("roleId") String roleIdStr);

    @GetMapping("/roles")
    @PreAuthorize("hasAnyAuthority('SYS_ADMIN', 'TENANT_ADMIN')")
    public PageData<Role> getRoles(PageLink pageLink);

    @DeleteMapping("/role/{roleId}")
    @PreAuthorize("hasAnyAuthority('SYS_ADMIN', 'TENANT_ADMIN')")
    public void deleteRole(@PathVariable("roleId") String roleIdStr);
}
```

#### EntityGroupController

**File:** `application/src/main/java/org/thingsboard/server/controller/EntityGroupController.java`

```java
@RestController
@RequestMapping("/api")
public class EntityGroupController extends BaseController {

    @PostMapping("/entityGroup")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public EntityGroup saveEntityGroup(@RequestBody EntityGroup entityGroup);

    @GetMapping("/entityGroup/{entityGroupId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public EntityGroup getEntityGroupById(@PathVariable("entityGroupId") String entityGroupIdStr);

    @GetMapping("/entityGroups/{type}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public PageData<EntityGroup> getEntityGroups(@PathVariable("type") String type, PageLink pageLink);

    @PostMapping("/entityGroup/{entityGroupId}/entity/{entityId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void addEntityToGroup(@PathVariable("entityGroupId") String entityGroupIdStr,
                                  @PathVariable("entityId") String entityIdStr);

    @DeleteMapping("/entityGroup/{entityGroupId}/entity/{entityId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void removeEntityFromGroup(@PathVariable("entityGroupId") String entityGroupIdStr,
                                       @PathVariable("entityId") String entityIdStr);

    @GetMapping("/entityGroup/{entityGroupId}/entities")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public PageData<ShortEntityView> getEntitiesInGroup(@PathVariable("entityGroupId") String entityGroupIdStr,
                                                         PageLink pageLink);

    @DeleteMapping("/entityGroup/{entityGroupId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void deleteEntityGroup(@PathVariable("entityGroupId") String entityGroupIdStr);
}
```

#### UserGroupController

**File:** `application/src/main/java/org/thingsboard/server/controller/UserGroupController.java`

```java
@RestController
@RequestMapping("/api")
public class UserGroupController extends BaseController {

    @PostMapping("/userGroup")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public UserGroup saveUserGroup(@RequestBody UserGroup userGroup);

    @GetMapping("/userGroup/{userGroupId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public UserGroup getUserGroupById(@PathVariable("userGroupId") String userGroupIdStr);

    @GetMapping("/userGroups")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public PageData<UserGroup> getUserGroups(PageLink pageLink);

    @PostMapping("/userGroup/{userGroupId}/user/{userId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void addUserToGroup(@PathVariable("userGroupId") String userGroupIdStr,
                                @PathVariable("userId") String userIdStr);

    @DeleteMapping("/userGroup/{userGroupId}/user/{userId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void removeUserFromGroup(@PathVariable("userGroupId") String userGroupIdStr,
                                     @PathVariable("userId") String userIdStr);

    @GetMapping("/userGroup/{userGroupId}/users")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public PageData<User> getUsersInGroup(@PathVariable("userGroupId") String userGroupIdStr,
                                           PageLink pageLink);

    @DeleteMapping("/userGroup/{userGroupId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public void deleteUserGroup(@PathVariable("userGroupId") String userGroupIdStr);
}
```

#### GroupPermissionController

**File:** `application/src/main/java/org/thingsboard/server/controller/GroupPermissionController.java`

```java
@RestController
@RequestMapping("/api")
public class GroupPermissionController extends BaseController {

    @PostMapping("/groupPermission")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public GroupPermission saveGroupPermission(@RequestBody GroupPermission groupPermission);

    @GetMapping("/groupPermission/{groupPermissionId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public GroupPermission getGroupPermissionById(@PathVariable("groupPermissionId") String groupPermissionIdStr);

    @GetMapping("/userGroup/{userGroupId}/groupPermissions")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public List<GroupPermission> getGroupPermissionsByUserGroup(@PathVariable("userGroupId") String userGroupIdStr);

    @DeleteMapping("/groupPermission/{groupPermissionId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public void deleteGroupPermission(@PathVariable("groupPermissionId") String groupPermissionIdStr);
}
```

### Frontend Changes

#### New Angular Modules

Create in `ui-ngx/src/app/modules/home/pages/`:

- `role/` - Role management module
  - `role.component.ts` - Role list
  - `role-dialog.component.ts` - Role create/edit with permission matrix
  - `role.module.ts`
  - `role-routing.module.ts`

- `entity-group/` - Entity group management module
  - `entity-group.component.ts` - Group list by type
  - `entity-group-dialog.component.ts` - Group create/edit
  - `entity-group-entities.component.ts` - Manage entities in group
  - `entity-group.module.ts`

- `user-group/` - User group management module
  - `user-group.component.ts` - User group list
  - `user-group-dialog.component.ts` - Group create/edit
  - `user-group-users.component.ts` - Manage users in group
  - `user-group-permissions.component.ts` - GPE management
  - `user-group.module.ts`

#### Permission Matrix Component

**File:** `ui-ngx/src/app/shared/components/permission-matrix/`

A reusable component for editing role permissions:

```typescript
@Component({
  selector: 'tb-permission-matrix',
  templateUrl: './permission-matrix.component.html'
})
export class PermissionMatrixComponent {
  @Input() permissions: Map<Resource, Set<Operation>>;
  @Output() permissionsChange = new EventEmitter<Map<Resource, Set<Operation>>>();

  resources = Object.values(Resource);
  operations = Object.values(Operation);

  togglePermission(resource: Resource, operation: Operation): void {
    // Toggle logic
    this.permissionsChange.emit(this.permissions);
  }
}
```

#### Services

Create in `ui-ngx/src/app/core/http/`:

- `role.service.ts`
- `entity-group.service.ts`
- `user-group.service.ts`
- `group-permission.service.ts`

### Migration Strategy

1. **Create default roles** matching current Authority permissions:
   - "System Administrator" role → SYS_ADMIN permissions
   - "Tenant Administrator" role → TENANT_ADMIN permissions
   - "Customer User" role → CUSTOMER_USER permissions

2. **Create default user groups** for existing users:
   - One user group per tenant for tenant admins
   - One user group per customer for customer users

3. **Assign GPEs** linking default groups to default roles

4. **Maintain backward compatibility**:
   - Keep Authority enum and legacy permission checking
   - New RBAC takes precedence when configured
   - Fall back to legacy for users not in any group

---

## 2. Secrets Storage

### Overview

Implement a secure secrets vault with AES-256 encryption for storing sensitive credentials (API keys, passwords, certificates) that can be referenced in integrations and rule chains.

### Current CE State

- Device credentials stored in plaintext
- Integration credentials (AWS keys, SMTP passwords) stored in plaintext in JSON
- No encryption at rest for sensitive data
- No central secrets management

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS secret (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(32) NOT NULL,  -- 'TEXT' or 'FILE'
    encrypted_value BYTEA NOT NULL,
    description VARCHAR(1024),
    metadata JSONB,  -- For file secrets: filename, content_type, etc.
    CONSTRAINT secret_name_unq UNIQUE (tenant_id, name)
);

-- Index for tenant lookups
CREATE INDEX IF NOT EXISTS idx_secret_tenant_id ON secret(tenant_id);
```

### Entity Classes

#### Secret Entity

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/secret/Secret.java`

```java
public class Secret extends BaseData<SecretId> implements HasTenantId, HasName {
    private TenantId tenantId;
    private String name;
    private SecretType type;
    private String description;
    private JsonNode metadata;

    // Value is never exposed via API - only stored encrypted in DB
    // Transient field for create/update operations
    @JsonProperty(access = JsonProperty.Access.WRITE_ONLY)
    private transient String value;
}

public enum SecretType {
    TEXT,
    FILE
}
```

#### SecretId

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/id/SecretId.java`

```java
public class SecretId extends UUIDBased implements EntityId {
    @Override
    public EntityType getEntityType() {
        return EntityType.SECRET;
    }
}
```

### Encryption Service

**File:** `application/src/main/java/org/thingsboard/server/service/secret/SecretEncryptionService.java`

```java
public interface SecretEncryptionService {
    byte[] encrypt(String plaintext);
    String decrypt(byte[] ciphertext);
    byte[] encryptFile(byte[] fileContent);
    byte[] decryptFile(byte[] encryptedContent);
}
```

**File:** `application/src/main/java/org/thingsboard/server/service/secret/AesSecretEncryptionService.java`

```java
@Service
public class AesSecretEncryptionService implements SecretEncryptionService {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int GCM_IV_LENGTH = 12;
    private static final int GCM_TAG_LENGTH = 128;

    @Value("${secret.encryption.key}")
    private String masterKeyBase64;

    private SecretKey masterKey;

    @PostConstruct
    public void init() {
        byte[] keyBytes = Base64.getDecoder().decode(masterKeyBase64);
        this.masterKey = new SecretKeySpec(keyBytes, "AES");
    }

    @Override
    public byte[] encrypt(String plaintext) {
        try {
            byte[] iv = generateIv();
            Cipher cipher = Cipher.getInstance(ALGORITHM);
            GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
            cipher.init(Cipher.ENCRYPT_MODE, masterKey, parameterSpec);
            byte[] ciphertext = cipher.doFinal(plaintext.getBytes(StandardCharsets.UTF_8));

            // Prepend IV to ciphertext
            byte[] result = new byte[iv.length + ciphertext.length];
            System.arraycopy(iv, 0, result, 0, iv.length);
            System.arraycopy(ciphertext, 0, result, iv.length, ciphertext.length);
            return result;
        } catch (Exception e) {
            throw new RuntimeException("Encryption failed", e);
        }
    }

    @Override
    public String decrypt(byte[] encryptedData) {
        try {
            byte[] iv = Arrays.copyOfRange(encryptedData, 0, GCM_IV_LENGTH);
            byte[] ciphertext = Arrays.copyOfRange(encryptedData, GCM_IV_LENGTH, encryptedData.length);

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            GCMParameterSpec parameterSpec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
            cipher.init(Cipher.DECRYPT_MODE, masterKey, parameterSpec);
            byte[] plaintext = cipher.doFinal(ciphertext);
            return new String(plaintext, StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new RuntimeException("Decryption failed", e);
        }
    }

    private byte[] generateIv() {
        byte[] iv = new byte[GCM_IV_LENGTH];
        new SecureRandom().nextBytes(iv);
        return iv;
    }
}
```

### Secret Service

**File:** `dao/src/main/java/org/thingsboard/server/dao/secret/SecretService.java`

```java
public interface SecretService {
    Secret saveSecret(TenantId tenantId, Secret secret, String value);
    Secret findSecretById(TenantId tenantId, SecretId secretId);
    Secret findSecretByName(TenantId tenantId, String name);
    PageData<SecretInfo> findSecretsByTenantId(TenantId tenantId, PageLink pageLink);
    String getSecretValue(TenantId tenantId, SecretId secretId);
    byte[] getSecretFileContent(TenantId tenantId, SecretId secretId);
    void deleteSecret(TenantId tenantId, SecretId secretId);
}
```

### Secret Reference System

For rule engine nodes and integrations to reference secrets:

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/secret/SecretRef.java`

```java
public class SecretRef {
    private SecretId secretId;
    private String secretName;  // Alternative lookup

    public boolean isSecretReference() {
        return secretId != null || secretName != null;
    }
}
```

**File:** `application/src/main/java/org/thingsboard/server/service/secret/SecretResolutionService.java`

```java
public interface SecretResolutionService {
    /**
     * Resolves a secret reference to its actual value.
     * Used by rule engine nodes and integrations at runtime.
     */
    String resolveSecret(TenantId tenantId, SecretRef secretRef);

    /**
     * Resolves all secret references in a configuration object.
     * Scans for SecretRef fields and replaces them with actual values.
     */
    <T> T resolveSecrets(TenantId tenantId, T configuration);
}
```

### REST API Controller

**File:** `application/src/main/java/org/thingsboard/server/controller/SecretController.java`

```java
@RestController
@RequestMapping("/api")
public class SecretController extends BaseController {

    @PostMapping("/secret")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public Secret saveSecret(@RequestBody SecretCreateRequest request) {
        // Encrypts and stores secret
    }

    @GetMapping("/secret/{secretId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public SecretInfo getSecretById(@PathVariable("secretId") String secretIdStr) {
        // Returns metadata only, never the value
    }

    @GetMapping("/secrets")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public PageData<SecretInfo> getSecrets(PageLink pageLink);

    @DeleteMapping("/secret/{secretId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public void deleteSecret(@PathVariable("secretId") String secretIdStr);

    @PostMapping("/secret/file")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN')")
    public Secret saveFileSecret(@RequestParam("file") MultipartFile file,
                                  @RequestParam("name") String name,
                                  @RequestParam(value = "description", required = false) String description);
}
```

### Configuration

**File:** `application/src/main/resources/thingsboard.yml`

```yaml
secret:
  encryption:
    # AES-256 key (32 bytes, base64 encoded)
    # MUST be changed in production and stored securely
    key: "${SECRET_ENCRYPTION_KEY:your-base64-encoded-32-byte-key}"
```

### Frontend Changes

#### Secrets Management UI

Create in `ui-ngx/src/app/modules/home/pages/admin/secrets/`:

- `secrets.component.ts` - Secret list
- `secret-dialog.component.ts` - Create/edit secret
- `secrets.module.ts`

#### Secret Reference Component

**File:** `ui-ngx/src/app/shared/components/secret-ref/secret-ref.component.ts`

A reusable component for fields that can reference secrets:

```typescript
@Component({
  selector: 'tb-secret-ref',
  template: `
    <mat-form-field>
      <mat-label>{{ label }}</mat-label>
      <input matInput [type]="showValue ? 'text' : 'password'"
             [(ngModel)]="directValue" *ngIf="!useSecret">
      <mat-select [(ngModel)]="selectedSecretId" *ngIf="useSecret">
        <mat-option *ngFor="let secret of secrets" [value]="secret.id.id">
          {{ secret.name }}
        </mat-option>
      </mat-select>
      <button mat-icon-button matSuffix (click)="toggleUseSecret()">
        <mat-icon>{{ useSecret ? 'lock' : 'lock_open' }}</mat-icon>
      </button>
    </mat-form-field>
  `
})
export class SecretRefComponent {
  @Input() label: string;
  @Input() value: string | SecretRef;
  @Output() valueChange = new EventEmitter<string | SecretRef>();

  useSecret = false;
  directValue: string;
  selectedSecretId: string;
  secrets: SecretInfo[];
}
```

### Integration Points

Modify existing components to support secret references:

1. **Rule Engine Nodes** - Update configuration classes to accept `SecretRef` for sensitive fields
2. **Mail Settings** - SMTP password can reference a secret
3. **SMS Provider Config** - API keys can reference secrets
4. **OAuth2 Client** - Client secret can reference a secret

---

## 3. White-Labeling

### Overview

Enable customization of the ThingsBoard UI appearance at system, tenant, and customer levels with inheritance.

### Current CE State

- Static assets (logo, favicon) hardcoded in UI
- No per-tenant customization
- Theme colors defined in SCSS constants
- No login page customization

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS white_label_settings (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID,  -- NULL for system level
    customer_id UUID,  -- NULL for tenant level
    settings JSONB NOT NULL,
    CONSTRAINT white_label_settings_unq UNIQUE (tenant_id, customer_id)
);

-- Indexes
CREATE INDEX IF NOT EXISTS idx_white_label_tenant ON white_label_settings(tenant_id);
CREATE INDEX IF NOT EXISTS idx_white_label_customer ON white_label_settings(customer_id);
```

### Entity Classes

#### WhiteLabelSettings

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/white_label/WhiteLabelSettings.java`

```java
public class WhiteLabelSettings extends BaseData<WhiteLabelSettingsId> implements HasTenantId {
    private TenantId tenantId;
    private CustomerId customerId;
    private WhiteLabelConfig settings;
}

public class WhiteLabelConfig {
    // Application branding
    private String appTitle;
    private String faviconUrl;
    private LogoConfig logo;

    // Color palette
    private String primaryColor;
    private String accentColor;
    private String primaryTextColor;
    private String accentTextColor;

    // Platform info
    private boolean showPlatformName;
    private boolean showPlatformVersion;

    // Login page
    private LoginPageConfig loginPage;

    // Advanced CSS
    private String customCss;
}

public class LogoConfig {
    private String imageUrl;
    private Integer height;  // pixels
}

public class LoginPageConfig {
    private String domainName;
    private String pageTitle;
    private String logoUrl;
    private Integer logoHeight;
    private String faviconUrl;
    private String primaryColor;
    private String accentColor;
    private String backgroundColor;
    private String backgroundImageUrl;
}
```

### Service Layer

**File:** `dao/src/main/java/org/thingsboard/server/dao/white_label/WhiteLabelService.java`

```java
public interface WhiteLabelService {

    WhiteLabelSettings saveWhiteLabelSettings(WhiteLabelSettings settings);

    WhiteLabelSettings getSystemWhiteLabelSettings();

    WhiteLabelSettings getTenantWhiteLabelSettings(TenantId tenantId);

    WhiteLabelSettings getCustomerWhiteLabelSettings(TenantId tenantId, CustomerId customerId);

    /**
     * Returns merged settings with inheritance:
     * Customer inherits from Tenant inherits from System
     */
    WhiteLabelConfig getEffectiveWhiteLabelConfig(TenantId tenantId, CustomerId customerId);

    void deleteWhiteLabelSettings(WhiteLabelSettingsId id);
}
```

**File:** `dao/src/main/java/org/thingsboard/server/dao/white_label/DefaultWhiteLabelService.java`

```java
@Service
public class DefaultWhiteLabelService implements WhiteLabelService {

    @Override
    public WhiteLabelConfig getEffectiveWhiteLabelConfig(TenantId tenantId, CustomerId customerId) {
        // Start with system defaults
        WhiteLabelConfig config = getSystemDefaults();

        // Merge system level settings
        WhiteLabelSettings systemSettings = getSystemWhiteLabelSettings();
        if (systemSettings != null) {
            config = mergeConfig(config, systemSettings.getSettings());
        }

        // Merge tenant level settings
        if (tenantId != null && !tenantId.isNullUid()) {
            WhiteLabelSettings tenantSettings = getTenantWhiteLabelSettings(tenantId);
            if (tenantSettings != null) {
                config = mergeConfig(config, tenantSettings.getSettings());
            }
        }

        // Merge customer level settings
        if (customerId != null && !customerId.isNullUid()) {
            WhiteLabelSettings customerSettings = getCustomerWhiteLabelSettings(tenantId, customerId);
            if (customerSettings != null) {
                config = mergeConfig(config, customerSettings.getSettings());
            }
        }

        return config;
    }

    private WhiteLabelConfig mergeConfig(WhiteLabelConfig base, WhiteLabelConfig override) {
        // Non-null fields in override replace base values
        // ...
    }
}
```

### REST API Controller

**File:** `application/src/main/java/org/thingsboard/server/controller/WhiteLabelController.java`

```java
@RestController
@RequestMapping("/api")
public class WhiteLabelController extends BaseController {

    // System level (SYS_ADMIN only)
    @GetMapping("/whiteLabel/system")
    @PreAuthorize("hasAuthority('SYS_ADMIN')")
    public WhiteLabelSettings getSystemWhiteLabelSettings();

    @PostMapping("/whiteLabel/system")
    @PreAuthorize("hasAuthority('SYS_ADMIN')")
    public WhiteLabelSettings saveSystemWhiteLabelSettings(@RequestBody WhiteLabelSettings settings);

    // Tenant level
    @GetMapping("/whiteLabel/tenant")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public WhiteLabelSettings getTenantWhiteLabelSettings();

    @PostMapping("/whiteLabel/tenant")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public WhiteLabelSettings saveTenantWhiteLabelSettings(@RequestBody WhiteLabelSettings settings);

    // Customer level
    @GetMapping("/whiteLabel/customer/{customerId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public WhiteLabelSettings getCustomerWhiteLabelSettings(@PathVariable("customerId") String customerIdStr);

    @PostMapping("/whiteLabel/customer/{customerId}")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public WhiteLabelSettings saveCustomerWhiteLabelSettings(@PathVariable("customerId") String customerIdStr,
                                                              @RequestBody WhiteLabelSettings settings);

    // Get effective (merged) config for current user
    @GetMapping("/whiteLabel/effective")
    public WhiteLabelConfig getEffectiveWhiteLabelConfig();

    // Login page config (public endpoint for login page rendering)
    @GetMapping("/noauth/whiteLabel/loginPage")
    public LoginPageConfig getLoginPageConfig(@RequestParam(required = false) String domain);
}
```

### Frontend Changes

#### Dynamic Theme Service

**File:** `ui-ngx/src/app/core/services/white-label.service.ts`

```typescript
@Injectable({ providedIn: 'root' })
export class WhiteLabelService {

  private config$ = new BehaviorSubject<WhiteLabelConfig>(null);

  constructor(private http: HttpClient) {}

  loadConfig(): Observable<WhiteLabelConfig> {
    return this.http.get<WhiteLabelConfig>('/api/whiteLabel/effective').pipe(
      tap(config => {
        this.config$.next(config);
        this.applyConfig(config);
      })
    );
  }

  private applyConfig(config: WhiteLabelConfig): void {
    // Update document title
    document.title = config.appTitle || 'ThingsBoard';

    // Update favicon
    if (config.faviconUrl) {
      this.updateFavicon(config.faviconUrl);
    }

    // Apply CSS variables
    this.applyCssVariables(config);

    // Inject custom CSS
    if (config.customCss) {
      this.injectCustomCss(config.customCss);
    }
  }

  private applyCssVariables(config: WhiteLabelConfig): void {
    const root = document.documentElement;
    if (config.primaryColor) {
      root.style.setProperty('--tb-primary-color', config.primaryColor);
    }
    if (config.accentColor) {
      root.style.setProperty('--tb-accent-color', config.accentColor);
    }
    // ... more variables
  }

  private injectCustomCss(css: string): void {
    let styleElement = document.getElementById('tb-custom-css');
    if (!styleElement) {
      styleElement = document.createElement('style');
      styleElement.id = 'tb-custom-css';
      document.head.appendChild(styleElement);
    }
    styleElement.textContent = css;
  }
}
```

#### Theme SCSS Changes

**File:** `ui-ngx/src/theme.scss`

Convert hardcoded colors to CSS variables:

```scss
// Before (hardcoded)
$tb-primary-color: #305680;

// After (CSS variable with fallback)
$tb-primary-color: var(--tb-primary-color, #305680);
$tb-accent-color: var(--tb-accent-color, #527dad);
$tb-primary-text-color: var(--tb-primary-text-color, #ffffff);
```

#### White-Label Admin UI

Create in `ui-ngx/src/app/modules/home/pages/admin/white-label/`:

- `white-label.component.ts` - Main settings page
- `white-label-login.component.ts` - Login page customization
- `white-label-preview.component.ts` - Live preview
- `white-label.module.ts`

#### Logo Component Updates

**File:** `ui-ngx/src/app/shared/components/logo.component.ts`

```typescript
@Component({
  selector: 'tb-logo',
  template: `
    <a [href]="logoConfig?.link || '/'" [target]="logoConfig?.target || '_self'">
      <img [src]="logoUrl" [style.height.px]="logoHeight" alt="Logo">
    </a>
  `
})
export class LogoComponent implements OnInit {
  logoUrl: string;
  logoHeight: number;
  logoConfig: LogoConfig;

  constructor(private whiteLabelService: WhiteLabelService) {}

  ngOnInit(): void {
    this.whiteLabelService.config$.subscribe(config => {
      if (config?.logo) {
        this.logoUrl = config.logo.imageUrl;
        this.logoHeight = config.logo.height || 36;
      } else {
        this.logoUrl = 'assets/logo_title_white.svg';
        this.logoHeight = 36;
      }
    });
  }
}
```

#### Login Page Updates

**File:** `ui-ngx/src/app/modules/login/login.component.ts`

Fetch and apply login page config before rendering:

```typescript
ngOnInit(): void {
  // Get domain from URL
  const domain = window.location.hostname;

  this.http.get<LoginPageConfig>(`/api/noauth/whiteLabel/loginPage?domain=${domain}`)
    .subscribe(config => {
      this.applyLoginConfig(config);
    });
}

private applyLoginConfig(config: LoginPageConfig): void {
  if (config.pageTitle) {
    document.title = config.pageTitle;
  }
  if (config.backgroundColor) {
    document.body.style.backgroundColor = config.backgroundColor;
  }
  // Apply other login-specific styling
}
```

---

## 4. Mail Templates

### Overview

Enable per-tenant customization of email templates for system notifications (activation, password reset, etc.).

### Current CE State

- Email templates are static Freemarker files
- No per-tenant override capability
- Templates located in `application/src/main/resources/templates/`

### Database Schema Changes

Extend `admin_settings` to support tenant-level mail templates, or create a dedicated table:

```sql
CREATE TABLE IF NOT EXISTS mail_template (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID,  -- NULL for system default
    template_type VARCHAR(64) NOT NULL,  -- 'ACTIVATION', 'PASSWORD_RESET', etc.
    subject VARCHAR(512) NOT NULL,
    body TEXT NOT NULL,
    CONSTRAINT mail_template_unq UNIQUE (tenant_id, template_type)
);
```

### Entity Classes

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/mail/MailTemplate.java`

```java
public class MailTemplate extends BaseData<MailTemplateId> implements HasTenantId {
    private TenantId tenantId;
    private MailTemplateType templateType;
    private String subject;
    private String body;  // HTML with Freemarker variables
}

public enum MailTemplateType {
    ACTIVATION("User Activation"),
    PASSWORD_RESET("Password Reset"),
    ACCOUNT_LOCKOUT("Account Lockout"),
    TEST("Test Email"),
    MFA_CODE("MFA Verification Code");

    private final String displayName;
}
```

### Service Layer

**File:** `application/src/main/java/org/thingsboard/server/service/mail/MailTemplateService.java`

```java
public interface MailTemplateService {

    MailTemplate saveMailTemplate(TenantId tenantId, MailTemplate template);

    MailTemplate getMailTemplate(TenantId tenantId, MailTemplateType type);

    List<MailTemplate> getMailTemplates(TenantId tenantId);

    /**
     * Returns tenant template if exists, otherwise system default
     */
    MailTemplate getEffectiveMailTemplate(TenantId tenantId, MailTemplateType type);

    void deleteMailTemplate(MailTemplateId id);

    void resetToDefault(TenantId tenantId, MailTemplateType type);
}
```

### Mail Service Updates

**File:** `application/src/main/java/org/thingsboard/server/service/mail/DefaultMailService.java`

Modify to use template service:

```java
@Service
public class DefaultMailService implements MailService {

    @Autowired
    private MailTemplateService mailTemplateService;

    @Override
    public void sendActivationEmail(String activationLink, String email, TenantId tenantId) {
        MailTemplate template = mailTemplateService.getEffectiveMailTemplate(
            tenantId, MailTemplateType.ACTIVATION);

        Map<String, Object> model = new HashMap<>();
        model.put("activationLink", activationLink);
        model.put("email", email);
        // Add branding variables if white-labeling is enabled

        String subject = processTemplate(template.getSubject(), model);
        String body = processTemplate(template.getBody(), model);

        sendMail(email, subject, body);
    }
}
```

### REST API Controller

**File:** `application/src/main/java/org/thingsboard/server/controller/MailTemplateController.java`

```java
@RestController
@RequestMapping("/api")
public class MailTemplateController extends BaseController {

    @GetMapping("/mailTemplate/{type}")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public MailTemplate getMailTemplate(@PathVariable("type") String type);

    @GetMapping("/mailTemplates")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public List<MailTemplate> getMailTemplates();

    @PostMapping("/mailTemplate")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public MailTemplate saveMailTemplate(@RequestBody MailTemplate template);

    @DeleteMapping("/mailTemplate/{type}")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public void resetMailTemplate(@PathVariable("type") String type);

    @PostMapping("/mailTemplate/preview")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public MailPreview previewMailTemplate(@RequestBody MailTemplate template);

    @GetMapping("/mailTemplate/variables/{type}")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public List<TemplateVariable> getAvailableVariables(@PathVariable("type") String type);
}
```

### Default Templates

Create default templates that can be overridden:

**Activation Email:**
```html
Subject: Activate your ${appTitle} account

<html>
<body>
  <h2>Welcome to ${appTitle}!</h2>
  <p>Please click the link below to activate your account:</p>
  <p><a href="${activationLink}">Activate Account</a></p>
  <p>If you did not request this, please ignore this email.</p>
</body>
</html>
```

### Frontend Changes

#### Mail Template Editor

Create in `ui-ngx/src/app/modules/home/pages/admin/mail-templates/`:

- `mail-templates.component.ts` - Template list
- `mail-template-editor.component.ts` - Edit template with preview
- `mail-templates.module.ts`

Features:
- Dropdown to select template type
- Subject line editor
- Rich text / HTML body editor
- Available variables list
- Live preview with sample data
- Reset to default button

---

## 5. Reporting System

### Overview

Implement a comprehensive reporting system with:
- Report template builder (drag-and-drop)
- PDF and CSV output formats
- Chart embedding (11 chart types)
- Dashboard/widget screenshot embedding
- Subreport support for modular reports
- Scheduling via external triggers or simple internal scheduler
- Delivery via notification channels

### Database Schema

```sql
-- Report templates
CREATE TABLE IF NOT EXISTS report_template (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(32) NOT NULL,  -- 'REPORT' or 'SUBREPORT'
    format VARCHAR(32) NOT NULL,  -- 'PDF' or 'CSV'
    configuration JSONB NOT NULL,
    file_name_pattern VARCHAR(255),
    description VARCHAR(1024),
    CONSTRAINT report_template_name_unq UNIQUE (tenant_id, name)
);

-- Generated reports (history)
CREATE TABLE IF NOT EXISTS report (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    template_id UUID NOT NULL,
    user_id UUID NOT NULL,  -- Generated on behalf of
    status VARCHAR(32) NOT NULL,  -- 'PENDING', 'GENERATING', 'COMPLETED', 'FAILED'
    format VARCHAR(32) NOT NULL,
    file_name VARCHAR(255),
    file_data BYTEA,  -- Or store in TbResource
    error_message TEXT,
    parameters JSONB
);

-- Report schedules (simple scheduler)
CREATE TABLE IF NOT EXISTS report_schedule (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    template_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    enabled BOOLEAN DEFAULT TRUE,
    schedule_config JSONB NOT NULL,  -- cron or simple schedule
    user_id UUID NOT NULL,  -- Execute as this user
    delivery_config JSONB NOT NULL,  -- notification template, recipients
    last_execution_time BIGINT,
    next_execution_time BIGINT,
    CONSTRAINT report_schedule_name_unq UNIQUE (tenant_id, name)
);

-- Indexes
CREATE INDEX IF NOT EXISTS idx_report_tenant ON report(tenant_id);
CREATE INDEX IF NOT EXISTS idx_report_template ON report(template_id);
CREATE INDEX IF NOT EXISTS idx_report_schedule_next ON report_schedule(next_execution_time) WHERE enabled = true;
```

### Entity Classes

#### ReportTemplate

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/report/ReportTemplate.java`

```java
public class ReportTemplate extends BaseData<ReportTemplateId> implements HasTenantId, HasName {
    private TenantId tenantId;
    private String name;
    private ReportTemplateType type;  // REPORT or SUBREPORT
    private ReportFormat format;  // PDF or CSV
    private ReportConfiguration configuration;
    private String fileNamePattern;
    private String description;
}

public enum ReportTemplateType {
    REPORT,
    SUBREPORT
}

public enum ReportFormat {
    PDF,
    CSV
}
```

#### ReportConfiguration

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/report/ReportConfiguration.java`

```java
public class ReportConfiguration {
    private List<ReportComponent> components;
    private PageSettings pageSettings;
    private List<ReportDatasource> datasources;
}

public class PageSettings {
    private PageSize pageSize;  // A4, LETTER, etc.
    private PageOrientation orientation;
    private MarginSettings margins;
    private HeaderFooterConfig header;
    private HeaderFooterConfig footer;
}

public abstract class ReportComponent {
    private String id;
    private ReportComponentType type;
    private LayoutSettings layout;
}

public enum ReportComponentType {
    HEADING,
    TEXT,
    RICH_TEXT,
    TABLE,
    ENTITY_TABLE,
    ALARM_TABLE,
    CHART,
    IMAGE,
    DASHBOARD,
    WIDGET,
    SUBREPORT,
    PAGE_BREAK,
    DIVIDER
}
```

#### Chart Components

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/report/components/ChartComponent.java`

```java
public class ChartComponent extends ReportComponent {
    private ChartType chartType;
    private ChartConfiguration config;
    private String datasourceId;
    private List<ChartSeries> series;
    private TimeWindowConfig timeWindow;
    private AxisConfig xAxis;
    private AxisConfig yAxis;
    private LegendConfig legend;
    private List<ThresholdConfig> thresholds;
}

public enum ChartType {
    TIME_SERIES,
    LINE,
    BAR,
    POINT,
    STATE,
    BAR_WITH_LABELS,
    RANGE,
    BARS,
    PIE,
    DOUGHNUT,
    HORIZONTAL_DOUGHNUT
}
```

#### Dashboard Embedding Component

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/report/components/DashboardComponent.java`

```java
public class DashboardComponent extends ReportComponent {
    private DashboardId dashboardId;
    private String dashboardState;
    private String datasourceId;  // For entity context
    private TimeWindowConfig timeWindow;
    private String timezone;
}
```

#### Subreport Component

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/report/components/SubreportComponent.java`

```java
public class SubreportComponent extends ReportComponent {
    private ReportTemplateId subreportTemplateId;
    private String datasourceId;  // Entities to iterate over
}
```

### Report Generation Service

**File:** `application/src/main/java/org/thingsboard/server/service/report/ReportGenerationService.java`

```java
public interface ReportGenerationService {

    /**
     * Generate report synchronously (for testing/preview)
     */
    Report generateReport(TenantId tenantId, ReportTemplateId templateId,
                          UserId userId, ReportParameters parameters);

    /**
     * Queue report for async generation
     */
    ReportId queueReportGeneration(TenantId tenantId, ReportTemplateId templateId,
                                    UserId userId, ReportParameters parameters);

    /**
     * Get report status and result
     */
    Report getReport(TenantId tenantId, ReportId reportId);

    /**
     * Download generated report file
     */
    byte[] downloadReport(TenantId tenantId, ReportId reportId);
}
```

### PDF Rendering Service

**File:** `application/src/main/java/org/thingsboard/server/service/report/rendering/PdfRenderingService.java`

```java
public interface PdfRenderingService {

    byte[] renderReport(ReportTemplate template, ReportContext context);

    byte[] renderComponent(ReportComponent component, ReportContext context);
}
```

**Implementation using Apache PDFBox:**

```java
@Service
public class PdfBoxRenderingService implements PdfRenderingService {

    @Override
    public byte[] renderReport(ReportTemplate template, ReportContext context) {
        try (PDDocument document = new PDDocument()) {
            ReportConfiguration config = template.getConfiguration();

            for (ReportComponent component : config.getComponents()) {
                renderComponent(document, component, context);
            }

            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            document.save(baos);
            return baos.toByteArray();
        }
    }

    private void renderComponent(PDDocument document, ReportComponent component,
                                  ReportContext context) {
        switch (component.getType()) {
            case HEADING:
                renderHeading(document, (HeadingComponent) component, context);
                break;
            case TABLE:
            case ENTITY_TABLE:
                renderTable(document, (TableComponent) component, context);
                break;
            case CHART:
                renderChart(document, (ChartComponent) component, context);
                break;
            case DASHBOARD:
                renderDashboardScreenshot(document, (DashboardComponent) component, context);
                break;
            case SUBREPORT:
                renderSubreport(document, (SubreportComponent) component, context);
                break;
            // ... other component types
        }
    }
}
```

### Chart Rendering Service

**File:** `application/src/main/java/org/thingsboard/server/service/report/rendering/ChartRenderingService.java`

```java
public interface ChartRenderingService {
    /**
     * Render chart to image bytes (PNG)
     */
    byte[] renderChart(ChartComponent chart, ReportContext context);
}
```

Options for implementation:
1. **JFreeChart** - Pure Java charting library
2. **XChart** - Simple charting library
3. **Server-side rendering** with headless browser (for complex charts matching frontend)

### Dashboard Screenshot Service

**File:** `application/src/main/java/org/thingsboard/server/service/report/rendering/DashboardScreenshotService.java`

```java
public interface DashboardScreenshotService {
    /**
     * Capture dashboard as PNG image
     */
    byte[] captureDashboard(DashboardId dashboardId, String state,
                            EntityId entityContext, TimeWindow timeWindow,
                            UserId asUser);
}
```

Implementation requires headless browser:
- **Playwright** (recommended) - Modern, supports multiple browsers
- **Puppeteer** (via Node.js subprocess)
- **Selenium** with headless Chrome

```java
@Service
public class PlaywrightDashboardScreenshotService implements DashboardScreenshotService {

    private Playwright playwright;
    private Browser browser;

    @PostConstruct
    public void init() {
        playwright = Playwright.create();
        browser = playwright.chromium().launch(new BrowserType.LaunchOptions()
            .setHeadless(true));
    }

    @Override
    public byte[] captureDashboard(DashboardId dashboardId, String state,
                                    EntityId entityContext, TimeWindow timeWindow,
                                    UserId asUser) {
        try (BrowserContext context = browser.newContext();
             Page page = context.newPage()) {

            // Generate auth token for user
            String token = generateServiceToken(asUser);

            // Build dashboard URL with parameters
            String url = buildDashboardUrl(dashboardId, state, entityContext, timeWindow, token);

            // Navigate and wait for load
            page.navigate(url);
            page.waitForLoadState(LoadState.NETWORKIDLE);

            // Wait for widgets to render
            page.waitForTimeout(2000);

            // Capture screenshot
            return page.screenshot(new Page.ScreenshotOptions()
                .setFullPage(true)
                .setType(ScreenshotType.PNG));
        }
    }
}
```

### CSV Generation Service

**File:** `application/src/main/java/org/thingsboard/server/service/report/rendering/CsvRenderingService.java`

```java
@Service
public class CsvRenderingService {

    public byte[] renderReport(ReportTemplate template, ReportContext context) {
        StringBuilder csv = new StringBuilder();

        for (ReportComponent component : template.getConfiguration().getComponents()) {
            if (component instanceof TableComponent) {
                renderTableToCsv(csv, (TableComponent) component, context);
            }
        }

        return csv.toString().getBytes(StandardCharsets.UTF_8);
    }
}
```

### Report Scheduler

**File:** `application/src/main/java/org/thingsboard/server/service/report/ReportSchedulerService.java`

```java
public interface ReportSchedulerService {

    ReportSchedule saveSchedule(TenantId tenantId, ReportSchedule schedule);

    ReportSchedule getSchedule(TenantId tenantId, ReportScheduleId scheduleId);

    PageData<ReportSchedule> getSchedules(TenantId tenantId, PageLink pageLink);

    void deleteSchedule(TenantId tenantId, ReportScheduleId scheduleId);

    void enableSchedule(TenantId tenantId, ReportScheduleId scheduleId, boolean enabled);

    /**
     * Manually trigger a scheduled report
     */
    ReportId triggerSchedule(TenantId tenantId, ReportScheduleId scheduleId);
}
```

**Simple Scheduler Implementation:**

```java
@Service
public class DefaultReportSchedulerService implements ReportSchedulerService {

    @Scheduled(fixedRate = 60000)  // Check every minute
    public void processSchedules() {
        long now = System.currentTimeMillis();

        List<ReportSchedule> dueSchedules = reportScheduleDao
            .findDueSchedules(now);

        for (ReportSchedule schedule : dueSchedules) {
            try {
                executeSchedule(schedule);
                updateNextExecutionTime(schedule);
            } catch (Exception e) {
                log.error("Failed to execute report schedule: {}", schedule.getId(), e);
            }
        }
    }

    private void executeSchedule(ReportSchedule schedule) {
        // Generate report
        Report report = reportGenerationService.generateReport(
            schedule.getTenantId(),
            schedule.getTemplateId(),
            schedule.getUserId(),
            new ReportParameters()
        );

        // Deliver via notification
        deliverReport(schedule, report);
    }
}
```

### External Trigger API

For triggering reports from external systems:

**File:** `application/src/main/java/org/thingsboard/server/controller/ReportController.java`

```java
@RestController
@RequestMapping("/api")
public class ReportController extends BaseController {

    // Template management
    @PostMapping("/report/template")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public ReportTemplate saveReportTemplate(@RequestBody ReportTemplate template);

    @GetMapping("/report/template/{templateId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public ReportTemplate getReportTemplate(@PathVariable("templateId") String templateIdStr);

    @GetMapping("/report/templates")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public PageData<ReportTemplate> getReportTemplates(PageLink pageLink);

    @DeleteMapping("/report/template/{templateId}")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public void deleteReportTemplate(@PathVariable("templateId") String templateIdStr);

    // Report generation
    @PostMapping("/report/generate")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public Report generateReport(@RequestBody ReportGenerationRequest request);

    @PostMapping("/report/generate/async")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public ReportId queueReportGeneration(@RequestBody ReportGenerationRequest request);

    @GetMapping("/report/{reportId}")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public Report getReport(@PathVariable("reportId") String reportIdStr);

    @GetMapping("/report/{reportId}/download")
    @PreAuthorize("hasAnyAuthority('TENANT_ADMIN', 'CUSTOMER_USER')")
    public ResponseEntity<Resource> downloadReport(@PathVariable("reportId") String reportIdStr);

    // Schedule management
    @PostMapping("/report/schedule")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public ReportSchedule saveReportSchedule(@RequestBody ReportSchedule schedule);

    @GetMapping("/report/schedules")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public PageData<ReportSchedule> getReportSchedules(PageLink pageLink);

    @PostMapping("/report/schedule/{scheduleId}/trigger")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public ReportId triggerReportSchedule(@PathVariable("scheduleId") String scheduleIdStr);

    // Test/preview
    @PostMapping("/report/template/test")
    @PreAuthorize("hasAuthority('TENANT_ADMIN')")
    public Report generateTestReport(@RequestBody ReportTemplate template);
}
```

### Dependencies to Add

**File:** `pom.xml`

```xml
<!-- PDF Generation -->
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>pdfbox</artifactId>
    <version>3.0.0</version>
</dependency>

<!-- Chart rendering (option 1: JFreeChart) -->
<dependency>
    <groupId>org.jfree</groupId>
    <artifactId>jfreechart</artifactId>
    <version>1.5.4</version>
</dependency>

<!-- Headless browser for dashboard screenshots -->
<dependency>
    <groupId>com.microsoft.playwright</groupId>
    <artifactId>playwright</artifactId>
    <version>1.40.0</version>
</dependency>

<!-- CSV generation (already have Apache Commons CSV) -->
```

### Frontend Changes

#### Report Builder

Create in `ui-ngx/src/app/modules/home/pages/report/`:

- `report-templates.component.ts` - Template list
- `report-builder/`
  - `report-builder.component.ts` - Main drag-and-drop editor
  - `component-library.component.ts` - Available components panel
  - `component-config/` - Configuration dialogs for each component type
  - `preview-panel.component.ts` - Live preview
- `report-schedules.component.ts` - Schedule management
- `report-history.component.ts` - Generated reports list
- `report.module.ts`

#### Component Configuration Dialogs

Each report component type needs a configuration dialog:

- `heading-config.component.ts`
- `text-config.component.ts`
- `table-config.component.ts`
- `entity-table-config.component.ts`
- `chart-config.component.ts` - Chart type selection, series config, axes, etc.
- `dashboard-config.component.ts` - Dashboard selection, state, time window
- `subreport-config.component.ts` - Subreport template selection

---

## 6. Data Ingestion

### Overview

While the full PE Platform Integrations system is out of scope, data from external platforms (LoRaWAN, Sigfox, cloud IoT platforms) can be ingested using existing CE capabilities with minimal additions.

### Option A: Use Existing APIs (No Code Changes)

ThingsBoard CE already supports data ingestion via:

#### HTTP API
```
POST /api/v1/{deviceToken}/telemetry
POST /api/v1/{deviceToken}/attributes
```

External platforms can be configured to POST directly to these endpoints:

**ChirpStack/TTN Configuration:**
```
HTTP Integration URL: https://your-thingsboard.com/api/v1/${devEUI}/telemetry
```

**Sigfox Callback:**
```
URL: https://your-thingsboard.com/api/v1/{device}/telemetry
Method: POST
Content-Type: application/json
Body: {"temperature": {customData#temp}, "humidity": {customData#hum}}
```

#### MQTT Transport
```
Topic: v1/devices/me/telemetry
```

External MQTT bridges can publish to ThingsBoard's MQTT broker.

### Option B: Webhook Receiver (Minimal Code Changes)

Add dedicated webhook endpoints that accept platform-specific payload formats:

#### Database Schema (Optional)

```sql
-- Webhook configurations for different platforms
CREATE TABLE IF NOT EXISTS webhook_config (
    id UUID NOT NULL PRIMARY KEY,
    created_time BIGINT NOT NULL,
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    platform_type VARCHAR(64) NOT NULL,  -- 'CHIRPSTACK', 'TTN', 'SIGFOX', etc.
    device_name_expression VARCHAR(255),  -- How to extract device name from payload
    converter_script TEXT,  -- Optional JS/TBEL transformation
    enabled BOOLEAN DEFAULT TRUE,
    secret_key VARCHAR(255),  -- For payload verification
    CONSTRAINT webhook_config_name_unq UNIQUE (tenant_id, name)
);
```

#### Webhook Controller

**File:** `application/src/main/java/org/thingsboard/server/controller/WebhookController.java`

```java
@RestController
@RequestMapping("/api/v1/webhook")
public class WebhookController {

    @Autowired
    private WebhookService webhookService;

    /**
     * Generic webhook endpoint
     */
    @PostMapping("/{webhookId}")
    public ResponseEntity<Void> receiveWebhook(
            @PathVariable("webhookId") String webhookId,
            @RequestBody String payload,
            @RequestHeader Map<String, String> headers) {

        webhookService.processWebhook(webhookId, payload, headers);
        return ResponseEntity.ok().build();
    }

    /**
     * ChirpStack-specific endpoint
     */
    @PostMapping("/chirpstack/{tenantId}")
    public ResponseEntity<Void> receiveChirpStackWebhook(
            @PathVariable("tenantId") String tenantId,
            @RequestBody ChirpStackUplinkEvent event) {

        webhookService.processChirpStackUplink(tenantId, event);
        return ResponseEntity.ok().build();
    }

    /**
     * The Things Network endpoint
     */
    @PostMapping("/ttn/{tenantId}")
    public ResponseEntity<Void> receiveTtnWebhook(
            @PathVariable("tenantId") String tenantId,
            @RequestBody TtnUplinkMessage message) {

        webhookService.processTtnUplink(tenantId, message);
        return ResponseEntity.ok().build();
    }

    /**
     * Sigfox callback endpoint
     */
    @PostMapping("/sigfox/{tenantId}")
    public ResponseEntity<Void> receiveSigfoxCallback(
            @PathVariable("tenantId") String tenantId,
            @RequestBody SigfoxCallback callback) {

        webhookService.processSigfoxCallback(tenantId, callback);
        return ResponseEntity.ok().build();
    }
}
```

#### Webhook Service

**File:** `application/src/main/java/org/thingsboard/server/service/webhook/WebhookService.java`

```java
public interface WebhookService {

    void processWebhook(String webhookId, String payload, Map<String, String> headers);

    void processChirpStackUplink(String tenantId, ChirpStackUplinkEvent event);

    void processTtnUplink(String tenantId, TtnUplinkMessage message);

    void processSigfoxCallback(String tenantId, SigfoxCallback callback);
}
```

**File:** `application/src/main/java/org/thingsboard/server/service/webhook/DefaultWebhookService.java`

```java
@Service
public class DefaultWebhookService implements WebhookService {

    @Autowired
    private DeviceService deviceService;

    @Autowired
    private TelemetryService telemetryService;

    @Override
    public void processChirpStackUplink(String tenantIdStr, ChirpStackUplinkEvent event) {
        TenantId tenantId = TenantId.fromString(tenantIdStr);

        // Extract device identifier
        String devEui = event.getDeviceInfo().getDevEui();

        // Find or create device
        Device device = findOrCreateDevice(tenantId, devEui, "LoRaWAN Device");

        // Decode payload (Base64 → bytes → JSON via decoder)
        Map<String, Object> telemetry = decodePayload(event.getData(), event.getfPort());

        // Save telemetry
        saveTelemetry(device, telemetry, event.getTime());
    }

    @Override
    public void processTtnUplink(String tenantIdStr, TtnUplinkMessage message) {
        TenantId tenantId = TenantId.fromString(tenantIdStr);

        String devEui = message.getEndDeviceIds().getDevEui();
        Device device = findOrCreateDevice(tenantId, devEui, "TTN Device");

        // TTN may include decoded payload
        Map<String, Object> telemetry;
        if (message.getUplinkMessage().getDecodedPayload() != null) {
            telemetry = message.getUplinkMessage().getDecodedPayload();
        } else {
            telemetry = decodePayload(message.getUplinkMessage().getFrmPayload(),
                                       message.getUplinkMessage().getfPort());
        }

        saveTelemetry(device, telemetry, message.getReceivedAt());
    }

    private Device findOrCreateDevice(TenantId tenantId, String deviceName, String deviceType) {
        Device device = deviceService.findDeviceByTenantIdAndName(tenantId, deviceName);
        if (device == null) {
            device = new Device();
            device.setTenantId(tenantId);
            device.setName(deviceName);
            device.setType(deviceType);
            device = deviceService.saveDevice(device);
        }
        return device;
    }
}
```

#### Platform-Specific Payload Classes

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/webhook/ChirpStackUplinkEvent.java`

```java
public class ChirpStackUplinkEvent {
    private String deduplicationId;
    private String time;
    private DeviceInfo deviceInfo;
    private String devAddr;
    private boolean adr;
    private String dr;
    private int fCnt;
    private int fPort;
    private boolean confirmed;
    private String data;  // Base64 encoded payload
    private Object object;  // Decoded payload if codec configured
    private List<RxInfo> rxInfo;
    private TxInfo txInfo;

    @Data
    public static class DeviceInfo {
        private String tenantId;
        private String tenantName;
        private String applicationId;
        private String applicationName;
        private String deviceProfileId;
        private String deviceProfileName;
        private String deviceName;
        private String devEui;
    }
}
```

**File:** `common/data/src/main/java/org/thingsboard/server/common/data/webhook/TtnUplinkMessage.java`

```java
public class TtnUplinkMessage {
    private EndDeviceIds endDeviceIds;
    private String correlationIds;
    private String receivedAt;
    private UplinkMessage uplinkMessage;

    @Data
    public static class EndDeviceIds {
        private String deviceId;
        private String applicationIds;
        private String devEui;
        private String joinEui;
        private String devAddr;
    }

    @Data
    public static class UplinkMessage {
        private int fPort;
        private int fCnt;
        private String frmPayload;  // Base64
        private Map<String, Object> decodedPayload;
        private List<RxMetadata> rxMetadata;
        private Settings settings;
    }
}
```

### Documentation

Create documentation for users on how to configure external platforms:

**File:** `docs/data-ingestion/README.md`

```markdown
# Data Ingestion from External Platforms

## ChirpStack Integration

1. In ChirpStack, go to Application → Integrations
2. Add HTTP Integration
3. Configure:
   - Endpoint URL: `https://your-thingsboard.com/api/v1/webhook/chirpstack/{tenantId}`
   - Headers: (optional authentication)

## The Things Network Integration

1. In TTN Console, go to Application → Integrations → Webhooks
2. Add Webhook
3. Configure:
   - Base URL: `https://your-thingsboard.com/api/v1/webhook/ttn/{tenantId}`
   - Uplink message: enabled

## Sigfox Integration

1. In Sigfox Backend, go to Device Type → Callbacks
2. Add Callback
3. Configure:
   - Type: DATA / UPLINK
   - URL: `https://your-thingsboard.com/api/v1/webhook/sigfox/{tenantId}`
   - HTTP Method: POST
   - Content Type: application/json
   - Body: `{"device":"{device}","data":"{data}","time":{time}}`

## Direct HTTP API

For custom integrations, POST directly to:
```
POST /api/v1/{deviceToken}/telemetry
Content-Type: application/json

{"temperature": 25.5, "humidity": 60}
```
```

---

## Summary

This document covers the implementation requirements for:

1. **Advanced RBAC** - Custom roles, entity groups, user groups, group permissions, customer hierarchy
2. **Secrets Storage** - AES-256 encrypted vault with secret references
3. **White-Labeling** - Hierarchical branding with CSS customization
4. **Mail Templates** - Per-tenant email template customization
5. **Reporting** - Report builder, PDF/CSV generation, dashboard screenshots, scheduling
6. **Data Ingestion** - Webhook receivers for LoRaWAN/Sigfox/cloud platforms

Each section details the database schema, entity classes, service layer, REST APIs, and frontend components required for implementation.
