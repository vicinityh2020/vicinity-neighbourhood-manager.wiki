This section is about the gateway entity. In a real infrastructure, the a gateway entity represents 2 or 3 components:

* Gateway: Software that is used to communicate with the platform's communication server and the P2P network. See all information regarding the VICINITY Open Gateway [HERE](https://github.com/vicinityh2020/vicinity-neighbourhood-manager/blob/master/TBD). 
* Agent: [OPTIONAL] It is used to register the smart components of an infrastructure into the platform. It implements logic to handle the process of registering, updating and removing items from/to the platform. It needs to have the infrastructure components described in a common format. See all information regarding the VICINITY agent [HERE](https://github.com/vicinityh2020/vicinity-agent). 
* Adapter: It is the specific software that translates the infrastructure conventions, definitions or API endpoints into the common format. It is mapping all the properties and capabilities of each smart component so the platform can understand what it is. It could implement some of the agent functionalities depending on the needs.

To be able to manage the gateways in the platform, a user needs to have the system integrator role. Having this role opens the gateways view in the sidebar,
<br>

<div align="center"><img alt="gateway 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-sidebar.png"/></div>
<br>

and from this view it is possible to manage all the gateways. The image below is going to be referenced in the following sub-sections to describe all its details. 

<br>
<div align="center"><img alt="gateway 2" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-view.png"/></div>
<br>


---

<details>
<summary>Properties</summary>
<br>

<br>
<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>Name</td><td>Organisation name</td><td>NO</td></tr> 
<tr><td>CID</td><td>External ID</td><td>NO</td></tr>
<tr><td>BID* </td><td>Business ID</td><td>NO</td></tr>
<tr><td>Avatar</td><td>Organisation logo</td><td>YES</td></tr>
<tr><td>Location</td><td>Country or city</td><td>YES</td></tr>
<tr><td>Notes</td><td>Information about the organisation</td><td>YES</td></tr>
<tr><td>Skin color</td><td>Account app colour</td><td>YES</td></tr>
</table>
<br>

(*) If your organisation/association lacks BID or your are a legal person skip this field. You will be granted a random number.

Some of the properties can be modified/updated. To do so navigate to the organisation profile and update them using the edit buttons. The avatar can be updated by clicking over it. Note that **_in order to update the organisation profile you need to have the administrator role._**
<br>

<div align="center"><img alt="org profile" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-org-profile.png"/></div>  

</details>

<details>
<summary>Relationships</summary>
<br>

The organisation is linked to other entities as previously mentioned. 
<br>

<table>
<tr><th>Relation</th><th>Description</th></tr>
<tr><td>Gateways</td><td>All the infrastructures registered under the organisation</td></tr> 
<tr><td>Users</td><td>All the users registered under the organisation</td></tr>
<tr><td>Partners</td><td>Other organisations that agreed to be partners</td></tr>
<tr><td>Notifications</td><td>Some actions trigger notifications that are sent to the whole organisation</td></tr>
<tr><td>Audits</td><td>Keeps track of relevant events for the organisation (History)</td></tr>
</table>
<br>

To visually see all these relationships in the UI is very easy, see below how:

* Partners, audits and users: Directly in the organisation profile.
<br>

<div align="center"><img alt="relations 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-org-profile-relations.png"/></div>
<br>

* Gateways: In the side menu there is a tab dedicated to them. You need to be system integrator to see this menu.
<br>

<div align="center"><img alt="relations 2" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gateways.png"/></div>
<br>

* Notifications: The bell on the top menu shows all notifications addressed to the organisation.
<br>

<div align="center"><img alt="relations 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-notifications.png"/></div> 

</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Infrastructure-management">⬆️</a></div>