This section describes the item entity. In a real infrastructure, an item can be a smart device or a value-added service.

All the items need an adapter/agent and a gateway to be integrated in the platform. Once registered, users with service provider or device owner roles will be responsible for the services and devices respectively.

---

<details>
<summary>Properties</summary>
<br>

In the table is possible to see the most relevant properties, for those which are possible to update there will be a separate sub-section in the last section of this page ("Manage"). 

<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>Name</td><td>Friendly name</td><td>NO</td></tr> 
<tr><td>OID</td><td>External ID</td><td>NO</td></tr>
<tr><td>Type</td><td>Indicates if it is a service or device</td><td>NO</td></tr>
<tr><td>Visibility</td><td>Private, for friends, public</td><td>YES</td></tr> 
<tr><td>Info*</td><td>Thing description of the item</td><td>YES</td></tr>
<tr><td>Avatar**</td><td>Item logo</td><td>YES</td></tr>
<tr><td>Status</td><td>Enabled/Disabled</td><td>YES</td></tr>
</table>

(*) It can only be updated with the adapter/agent

(**) Can be updated clicking over it and selecting a new picture from the folder

</details>

<details>
<summary>Relationships</summary>
<br>

The items belong to a gateway and to a user. It can have contracts and audits. 
<br>

<table>
<tr><th>Relation</th><th>Description</th></tr>
<tr><td>Contracts</td><td>Agreement to share device data</td></tr> 
<tr><td>Audits</td><td>Most relevant events of the item (History)</td></tr> 
</table>
<br>

</details>

<details>
<summary>Manage</summary>
<br>

### Status & visibility

An item can go through several status and visibility levels, see the table below to understand some of the possible actions and effects in the item lifecycle. 

<br>
<table>
<tr><th>Action</th><th>Visibility</th><th>Status</th></tr>
<tr><td>Agent registers item in platform</td><td>Private</td><td>Disabled</td></tr> 
<tr><td>User enables item</td><td>Private</td><td>Enabled</td></tr>
<tr><td>User makes item visible for friends</td><td>Visible for friends</td><td>Enabled</td></tr>
<tr><td>User makes item public</td><td>Public</td><td>Enabled</td></tr>
<tr><td>User disables item</td><td>Private</td><td>Disabled</td></tr>
<tr><td>User deletes item</td><td>N/A</td><td>Deleted</td></tr>
</table>
<br>

**_IMPORTANT: In order to assign a visibility level the device must be enabled. As well, it is important to remember that the visibility level of a device must remain lower than the visibility of its user owner._**

Now we will see the all possible status and visibility levels and how to change them from the item profile.

1. Status

There are three possible status for an item:

* Disabled: When an item has just been registered, it appears as disabled in the platform. An item can be disabled by its owner anytime. Being disabled means that the item is private and is not visible in the P2P network. Furthermore a disabled item does not have owner assigned in the platform.

* Enabled: When a user claims an item, this turns to the enabled status. Now it is possible to change the visibility level and use it in contracts.

* Deleted: The owner of the item can decide to remove it from the platform. This will remove the item from all existing contracts and it will make it no longer visible in the platform. This action can also be triggered using the agent.

2. Visibility

There are also three visibility levels:

* Private: Only my organisation can see the item.

* Visible for friends: Other organisations that are partners with mine can see the item and request its data making use of a contract.

* Public: All organisations can see the item and request its data making use of a contract.

To change the visibility go to the item profile and use the option highlighted. Remember to enable the device and set the visibility of your user adequately.

### Move an item

It is possible to change the owner or gateway of an item without interfering existing contracts or doing any additional changes. For that it is necessary to be the current owner of the device or an organisation administrator. Nevertheless, there are some conditions that have to be met:
* Case of changing a gateway: New gateway needs to have the same type. I.e: Vicinity agent to Vicinity agent.
* Case of changing owner: New user need to have device owner or service provider role (Depending on the item you are moving). The privacy level of the item you are moving will be reduced if the new user has lower visibility, be aware that this can cause that your device will be removed from some contracts. **_Check the visibility of the new user to avoid issues._** 

Moving an item can be specially useful in the situation of a leaving employee or change of responsibilities within an organisation. The status of the items under the responsibility of this person will remain unchanged, but we can have a different person in charge.

To move an item go to the item profile and select one of the options in the move item menu. When you click over change owner or change gateway, you will see a dropdown menu where you can select the desired option and finish the process by clicking save. **_Note that if the device is disabled you will only be able to change the gateway because there is no item owner at the moment._**
 
### See the platform items

In the sidebar menu, there are two tabs for the items: Devices (Orange widget) and services (Yellow widget). These views show your items, public items and items of your friends that are flagged as "visible for friends". There are as well filtering options.

<br>
<div align="center"><img alt="items 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-items-sidebar-view.png"/></div>
<br>


</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Infrastructure-management">⬆️</a></div>