This section covers one of the last additions to the platform, the contracts. Through contracts is how devices and services of different organisations can share data and interact.

Currently there is only one contract type "Service Request". In this type of contract, services and devices from organisation_one can request to use a service from organisation_two. This service will be monitoring (or monitoring and controlling) those items that were added to the contract by organisation_one.

In order to create a contract we need to follow these steps:

* A user with role *Infrastructure Operator* selects a service (public or from a partner organisation)
* Then the *Infrastructure Operator* needs to choose the contract settings:
    * Select items (with fitting visibility) from his organisation. Can be from different users.
    * Choose if we want to give write rights to the service or not.
    * Approve the terms and conditions.
* A notification will be sent to the service owner.
* Once the service provider approves the contract, the service can start sharing data with the items belonging to the *Infrastructure Operator*, if he had any. All other items that belong to different users will not be part of the contract until their owners give consent.
* Therefore, the next step is to send a notification to all users so they can approve or reject the contract.
* In the end the contract is completed with the *Infrastructure Operator*, *Service Provider* and all other users that gave consent to share data.
* Any time a user can withdraw from the contract.

In the subsequent points we will define the properties, relations and actions that the contract has got in order to fulfil its purpose.

<br>
<div align="center"><img alt="main" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-contracts-main.png" width="300" height="600"/></div>
<br>

---

<details>
<summary>Properties</summary>

---

In the table is possible to see the most relevant properties, for those which are possible to update there will be a separate sub-section in the last section of this page ("Manage"). 

<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>CTID</td><td>External ID</td><td>NO</td></tr> 
<tr><td>IoT Owner*</td><td>Object with relevant info of the infrastructure owner</td><td>YES</td></tr>
<tr><td>Foreign IoT*</td><td>Object with relevant info of the service owner</td><td>YES</td></tr>
<tr><td>Status</td><td>Active or deleted</td><td>YES</td></tr> 
<tr><td>R/W</td><td>Monitor or monitor & control</td><td>NO</td></tr>
<tr><td>T&C</td><td>Terms and conditions</td><td>YES</td></tr>
<tr><td>Type</td><td>Right now, only service request</td><td>NO</td></tr>
</table>

(*) IoT Owner and foreign IoT contain:
* Users with items involved in the contract;
* Information about the organisations the users belong to;
* Items in the contract with a flag stating whether they are active or not;
* Flag indicating if the terms and conditions were accepted. Only the IoT Provider and the Service Provider need to approve the T&C on behalf of the rest of users. However, each user can decide if its devices are included in the contract.



---

</details>

<details>
<summary>Relationships</summary>

---

Each item and user involved in a contract has information of it stored in an array of contracts.

<table>
<tr><th>Property</th><th>Description</th><th>Update</th></tr>
<tr><td>CTID</td><td>External ID</td><td>NO</td></tr> 
<tr><td>ID</td><td>Mongo ID</td><td>NO</td></tr>
<tr><td>imForeign</td><td>If true, user is service provider</td><td>NO</td></tr>
<tr><td>imAdmin</td><td>If true, user is IoT Operator (or Service Provider if ImForeign = TRUE)</td><td>NO</td></tr> 
<tr><td>approved</td><td>Indicates whether the user has agreed T&C</td><td>YES</td></tr>
<tr><td>inactive</td><td>Array with user inactive devices</td><td>YES</td></tr>
<tr><td>readWrite</td><td>Contract with monitor or control capabilities</td><td>NO</td></tr>
<tr><td>contractingUser</td><td>ID of the administrator of the other side of the contract</td><td>NO</td></tr>
<tr><td>contractingParty</td><td>ID of the organisation of the other side of the contract</td><td>NO</td></tr>
</table>

---

</details>

<details>
<summary>Main views</summary>

---

### Request contract

To access this view a user with IoT Operator role needs to click on the "request service" button of any eligible service.

    1. Read the description of the service you are requesting. 
    2. Select the devices/services you would like to include in the contract.
    3. Grant control or control&monitoring permissions to the service over your infrastructure.
    4. Read and accept the terms and conditions.

<br>
<div align="center"><img alt="request" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-contracts-request.png" width="600" height="600"/></div>
<br>

### All contracts view

To access this view users with "device owner", "service provider" or "IoT Operator" roles, just need to click on the sidebar the contracts link.

    1. See if your organisation is providing (red flag) or using the service (green flag).
    2. See some important information: Service name, service provider name, owner of the infrastructure, number of items in the infrastructure, status of the contract, and type and permissions.
    3. Actions: Approve, see details and cancel contract.

<br>
<div align="center"><img alt="request" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-contracts-view.png" width="1000" height="200"/></div>
<br>

### All contracts view

To access this view users with "device owner", "service provider" or "IoT Operator" roles, just need to click on the sidebar the contracts link.

    1. Information of the service provider and service used.
    2. Legal description of the contract.
    3. Items info:
        * Name, OID, type of item, owner, status and actions.
        * Actions are affecting status of the items in the contract. It is possible to enable, disable and remove item from the contract.
    4. Contract action buttons:
        * Transfer contract, accept contract, remove contract and close details.

<br>
<div align="center"><img alt="request" src="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Images/img-contracts-detail.png" width="1000" height="500"/></div>
<br>

---

</details>

<details>
<summary>Manage</summary>

---

---

</details>

<details>
<summary>Update items in the contract</summary>

---

A system integrator may update devices or services in the infrastructure, and these items might be involved in some contracts. This could be an issue, since the updated item might have new properties or actions that were not included in the terms of conditions of previously existing contracts. To cope with this problem, the update process modifies the contracts in the following manner: 

* When updating a device:
    1. The device is put to disabled mode in all contracts.
    2. Contracts flag the device as inactive.
    3. The owner of the device is notified and then it is possible to revise the T&C and accept or reject them.
    4. If the device owner accepts the conditions the device will be added to the contract again, if not, will be permanently removed.

* When updating a service:
    1. The contract is moved to the state when all parties need to approve the T&C, it suffers a reset.
    2. The items included in the contract cannot communicate anymore, until their owners approve the new T&C.
    3. All the users involved in the contract are notified, and once they approve the T&C, the contract is re-established.

---

</details>

---

<div align="right"><a href="https://github.com/vicinityh2020/vicinity-neighbourhood-manager/wiki/Infrastructure-management">⬆️</a></div>