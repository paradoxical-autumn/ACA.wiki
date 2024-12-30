The ACAPermissions component is provided to restrict what component types users can access using ACA features. It is also used to completely disable the plugin for certain roles if needed.

>[!NOTE]
>By default, worlds will not have this component attached and it will need to be manually created

This permission handler will only affect nodes that return components. It does not affect nodes that grab the fields from blocked types. The main examples of nodes that are affect by this are:
- `AddComponent` (will fail)
- `RemoveComponent` (will fail)
- `ComponentFromSlot` (will return null)

While nodes like `FieldFromComponent` will continue to work fine. This behaviour may change within the future but is currently not a bug. If you believe a node that is currently unaffected by this hander should be affected, please open a security ticket ***on this repo*** (not YDMS', they have no input on this plugin.)

# Fields
## `is_ACA_Allowed` (bool)
Controls whether ACA is allowed for this user group. Can be used as a kill switch if needed.

## `BlockedTypes` (SyncTypeList)
A list of types that ACA should not be allowed to access for this user group.