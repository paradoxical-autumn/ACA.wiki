The ACAPermissions component is provided to restrict what component types users can access within a world. It is also used to complete cut off access to ACA if needed.

>[!NOTE]
>By default, worlds will not have this component attached and it will need to be manually created

# Fields
## `is_ACA_Allowed` (bool)
Controls whether ACA is allowed for this user group. Can be used as a kill switch if needed.

## `BlockedTypes` (SyncTypeList)
A list of types that ACA should not be allowed to access for this user group.