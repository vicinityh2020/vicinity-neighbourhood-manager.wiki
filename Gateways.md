This section is about the gateway entity. In a real infrastructure, the a gateway entity represents 2 or 3 components:

* Gateway: Software that is used to communicate with the platform's communication server and the P2P network. See all information regarding the VICINITY Open Gateway [HERE](https://github.com/vicinityh2020/vicinity-neighbourhood-manager/blob/master/TBD). 
* Agent: [OPTIONAL] It is used to register the smart components of an infrastructure into the platform. It implements logic to handle the process of registering, updating and removing items from/to the platform. It needs to have the infrastructure components described in a common format. See all information regarding the VICINITY agent [HERE](https://github.com/vicinityh2020/vicinity-agent). 
* Adapter: It is the specific software that translates the infrastructure conventions, definitions or API endpoints into the common format. It is mapping all the properties and capabilities of each smart component so the platform can understand what it is. It could implement some of the agent functionalities depending on the needs.

To be able to manage the gateways in the platform, a user needs to have the system integrator role. Having this role opens the gateways view in the sidebar,
<br>

<div align="center"><img alt="gateway 1" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-sidebar.png" width="300" height="600"/></div>
<br>

and from this view it is possible to manage all the gateways. The image below is going to be referenced in the following sub-sections to describe all its details. 

<br>
<div align="center"><img alt="gateway 2" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-view.png"/></div>
<div align="center">Example figure</div>
<br>


---

<details>
<summary>Properties</summary>
<br>

As we can see in the example figure there are 3 main properties.

<br>
<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>Name</td><td>Friendly name</td><td>YES</td></tr> 
<tr><td>ADID*</td><td>External ID</td><td>NO</td></tr>
<tr><td>Type</td><td>Indicates to which project belongs the infrastructure</td><td>YES</td></tr>
</table>
<br>

(*) This is an important field because when initialising the agent/adapter, this ID will be used in the authentication credentials together with the password. The password will be introduced by the system integrator when creating the gateway entity and will not be stored by the web application.

</details>

<details>
<summary>Relationships</summary>
<br>

The gateway belongs to an organisation and at the same time can have several items (devices and services). 
<br>

<table>
<tr><th>Relation</th><th>Description</th></tr>
<tr><td>Items</td><td>All the smart components and services</td></tr> 
</table>
<br>

In the example picture it is possible to see the count of items for each gateway, in addition, each item has in the profile the name and ADID of its gateway.

For system integrators using the Open Gateway API there are calls that return all items registered under the agent/adapter among other interesting options.

</details>

<details>
<summary>Manage</summary>
<br>

Here we will focus on the highlighted area of the example picture. Those are the actions that can be done over the gateway.

1. In the first place there is creating a new gateway. The process is simple just follow these steps:
    * Add a name
    * Select a type
    * Give a password
    * Submit the form

<br>
<div align="center"><img alt="gateway 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-create.png"/></div>
<br>

2. In the second place, there is a view/modify option. When clicking a new view opens with the gateway detail:

<br>
<div align="center"><img alt="gateway 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-profile.png"/></div>
<br>

If we click over modify the view changes and it is possible to update the name, type and password of the gateway.

<br>
<div align="center"><img alt="gateway 3" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-gat-modify.png"/></div>
<br>

3. At last, it is possible to remove a gateway from the platform.

</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Infrastructure-management">⬆️</a></div>