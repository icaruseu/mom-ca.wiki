The rights of a user are defined by the `xrx:role`, `xrx:community` elements in the user collections or by the role of the user in the database user administration.
The authentication control is addressed by `xrx:auth` in the widgets, services and modules.

# Role
The role of a user is defined in the element `xrx:role` in the `$user-id.role.xml` document in the user's collection. The element contains the [user roles](User-roles).

# Community
A "community" contains all users with special rights to a collection or archive. The community-membership of a user is defined by the `$user-id.community.xml` in the user's collection. It refers to the `atom:id` of the archival fonds.

The [community-module](https://github.com/icaruseu/mom-ca/blob/master/my/XRX/src/core/app/auth/community.xqm) handles the modification of community membership.