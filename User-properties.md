This section covers all user properties and relations to other entities. It will deal separately with the **_roles_**, since it is the most complex part of a user.

An organisation can have many users, and each of them can play one or several roles. Managing infrastructures, services or the organisation account are some of the tasks.
 
---

<details>
<summary>Properties</summary>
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

(*) **_The visibility of the user has to be always higher than the visibility of its devices and services._** Therefore if there is an attempt to give a device public visibility while the user is private or only visible to friends, there will be a warning notification stating the issue.

Some of the properties can be modified/updated. To do so navigate to the user profile and update them using the edit buttons. The avatar can be updated by clicking over it. Note that **_only a user can update its own properties._** An exception to this rule are the roles, which will be explained in the next section.

<div align="center"><img alt="org profile" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-user-properties.png"/></div>  

</details>

<details>
<summary>Relationships</summary>

The user is linked to other entities as previously mentioned. 

<table>
<tr><th>Relation</th><th>Description</th></tr>
<tr><td>Items</td><td>All the devices and services managed by the user</td></tr>
<tr><td>Contracts</td><td>Agreements to share data where the user participates</td></tr>
<tr><td>Notifications</td><td>Some actions trigger notifications that are sent to a single user</td></tr>
<tr><td>Audits</td><td>Keeps track of relevant events for the user (History)</td></tr>
</table>

To visually see all these relationships in the UI is very easy, see below how:

* Items, audits and contracts: Directly in the user profile.

<div align="center"><img alt="relations 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-user-profile-relations.png"/></div>

* Notifications: The bell on the top menu shows all notifications addressed to the user.

<div align="center"><img alt="relations 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-notifications.png"/></div> 

</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Organisation-and-user-management">⬆️</a></div>