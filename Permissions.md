# Updated concept
## Idea
Renamed permissions to entitlements to reduce wording-confusion. New concept will support configurable context types.

Entitlements are populated to the database from YAML at installation and from admin-page

## Entitlements

Scoes: self, owner, context, all
Context: freetext
ResolveContext: object -> context: db-Relation (Attribut) oder WHERE-Clause, für jeden angegebenen Context
Permissions: read (per attribute), write (per attribute), create, delete

## Workflow

EntitlementConfigLoader ->
PermissionResolver,
UserPermissionResolver ->
ContextResolver; =>
QueryBuilder

# Permission concept (depr.)
Permissions in Orodirs Notebook are stored as plain database objects with only a plain name. They are then organized into roles that are assigned to a user. Those roles can have a context-entry determining for which objects under what circumstances the permissions of that role are used. E.g. the game-master role has a campaign-context, restricting on which campaigns the inherited rights are valid for (Edit campaign, view GM-only information for a campaign etc.).

The context itself is stored on a role, but the effects of that context is determined by the permission. I.e. if a role has a campaign-context, and it has a context-scoped write-permission for campaigns but an all-scoped read-permission for campaigns, the campaign-context is only active for the context-scoped write-permission. Users that have that role assigned to them are still able to read all campaigns due to permission-scoping.

The effects of a permission are stored in a YAML-configuration with the following syntax:

```
- self
	objects:
		- user:
			access:
				read:
					- username
					- fullName
					- emailAddress
					- profileImageURL
					- locked
					- pwdReset
				write:
					- fullName
					- emailAddress
					- profileImageURL
					- password
					- pwdReset
			scope:
				- self
```

This permission grants a user read-access to the user-attributes username, fullName, emailAddress, profileImageURL, locked and pwdReset and grants the user write-access to the user-attributes fullName, emailAddress, profileImageURL, password and pwdReset.

# Scoping (depr.)
There are five types of scopes:
- self: The self-scope is only applicable to user-objects and allows users to read and write their own user-attributes.
- publicAccess: The publicAccess-scope determines access to context-specific objects with the visibility flag "public". This includes public lore information, public campaign-sections and public character infos.
- gm: The gm-scope determines access to context-specific objects with the visibility flag "gm". This includes game-master campaign-sections and game-master character infos.
- owner: The owner-scope determines access to objects with the visibility flag "private" such as private character infos.
- all: The all-scope determines access to all objects without any restrictions

# Permission combinations (depr.)
Both permissions and scopes are additive. That means, that for objects with the same scope, the read and write-permissions are simply concatenated. For objects with different scopes, all objects accessible to the combination of those scopes are accessible with the permissions defined for the scopes. For read-permissions this will be implemented as a UNION-select or serial processing of selects, for write-permissions this will be implemented as serial processing of updates.