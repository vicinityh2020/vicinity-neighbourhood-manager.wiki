This section covers all user properties and relations to other entities. It will deal separately with the **_roles_**, since it is the most complex part of a user.

An organisation can have many users, and each of them can play one or several roles. Managing infrastructures, services or the organisation account are some of the tasks.
 
---

<details>
<summary>Properties</summary>
<br>
<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>Name</td><td>User name</td><td>NO</td></tr> 
<tr><td>Email</td><td>Registration mail and external ID</td><td>NO</td></tr>
<tr><td>Contact Mail</td><td>E-mail address to contact user after registration</td><td>YES</td></tr>
<tr><td>Avatar</td><td>User logo</td><td>YES</td></tr>
<tr><td>Password</td><td>Credentials to log in the platform</td><td>YES</td></tr>
<tr><td>Occupation</td><td>Information about the organisation</td><td>YES</td></tr>
<tr><td>Visibility*</td><td>Who can see the user in the platform</td><td>YES</td></tr>
</table>
<br>

(*) <b>The visibility of the user has to be always higher than the visibility of its devices and services.</b> Therefore if there is an attempt to give a device public visibility while the user is private or only visible to friends, there will be a warning notification stating the issue.
<br>

Some of the properties can be modified/updated. To do so navigate to the user profile and update them using the edit buttons. The avatar can be updated by clicking over it. Note that **_only a user can update its own properties._** An exception to this rule are the roles, which will be explained in the next section.
<br>

<div align="center"><img alt="org profile" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-user-properties.png"/></div>  

</details>

<details>
<summary>Relationships</summary>
<br>

The user is linked to other entities as previously mentioned. 
<br>

<table>
<tr><th>Relation</th><th>Description</th></tr>
<tr><td>Items</td><td>All the devices and services managed by the user</td></tr>
<tr><td>Contracts</td><td>Agreements to share data where the user participates</td></tr>
<tr><td>Notifications</td><td>Some actions trigger notifications that are sent to a single user</td></tr>
<tr><td>Audits</td><td>Keeps track of relevant events for the user (History)</td></tr>
</table>
<br>

To visually see all these relationships in the UI is very easy, see below how:

* Items, audits and contracts: Directly in the user profile.
<br>

<div align="center"><img alt="relations 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-user-profile-relations.png"/></div>
<br>

* Notifications: The bell on the top menu shows all notifications addressed to the user.
<br>

<div align="center"><img alt="relations 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-notifications.png"/></div> 

</details>

<details>
<summary>Roles</summary>
<br>

There are 6 user roles in the platform:

* User: All users have this role by default.
* Administrator: The user that registers an organisation gets this role by default. It can be also granted to other users afterwards. It is necessary to be administrator in order to:
    * Modify organisation properties
    * Remove and organisation
    * Update users roles
* Device owner: A user with this role can enable devices. When enabling a device, the user becomes its responsible platform-wise and it can manage its properties and share its data.
* Service provider: A user with this role can enable services. When enabling a service, the user becomes its responsible platform-wise and it can manage its properties and share its data.
* System integrator: A user that can manage the gateways (agents/adapters) of the platform. Can create, update and remove gateways.
* Infrastructure operator: A user that can initiate contracts. In other words the responsible to choose which service can adequate to some of the devices of its organisation and request it. The infrastructure operator can be the owner of devices or not (having the role of device owner). In case the devices chosen to be part of a contract do not belong to the infrastructure operator, the actual owners will be asked for permission. The contract will be completed only with those devices whose owners agreed.

Additionally there is a role granted by the platform administrator:

* superUser: This role is reserved for developers interested in using the API. With this role is possible to use a faster registration method.

### Important notes regarding roles 

* There must be in all moments at least one organisation administrator.
* There are some roles that cannot be removed if the user is still bound to some of its responsibilities, i.e:
    * A device owner cannot be removed until the user does not have any devices under its responsibility. The devices can be either deleted, disabled or moved to another user.
    * A service provider cannot be removed until the user does not have any services under its responsibility. The services can be either deleted, disabled or moved to another user.
    * A infrastructure operator cannot be removed until all contracts it is responsible for are either moved to other infrastructure operator or cancelled.

### Where can the roles be changed?

As mentioned, only administrators can add/remove roles. Otherwise the process is simple and it is located under the organisation profile.
<br>

<div align="center"><img alt="roles 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-org-role-mgmt.png"/></div> 

<br>
<div align="center"><img alt="roles 2" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-org-role-mgmt-update.png"/></div> 

</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Organisation-and-user-management">⬆️</a></div>