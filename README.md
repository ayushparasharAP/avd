# avd
**Explain the connection flow of Entra Joined AVD?**
Session host maintains permanent outbound connection to rd broker.
User requests feed using Windows app or web browser. User authenticates with Azure AD and gets AAD token. The user presents the token to rdweb. Rdweb queries rdbroker (with AAD token) for resources. Rdbroker checks with the resource directory for geographical database. The geographical database contains the connection files (.rdp) and icons for every resource that the user has been provisioned.
The rd broker service returns the rdp files and application icons to the rd web service. The rd web service returns this information to the user device.
The user then requests connection using the rdp file. The remote session begins with a connection to Azure front door, which provides the global entry point to Azure virtual desktop. Azure front door directs the connection to the rd gateway service with the lowest latency. The gateway service queries the rd broker service for the session host (with token).
The broker orchestrates the connection between the user device and the session host. The broker service returns the session host to the same gateway service.
Depending on the configuration and available network protocols, below points are used to make the connection. 
reverse connect transport after both client and session host are connected to the gateway service, it starts relaying the rdp traffic using transmission control protocol (TCP) between the client and session host.
reverse connect transport is the default connection type.
Rdp shortpath is a direct user datagram protocol (UDP) based transport created between the user's device and the session host, bypassing the gateway service.

**How to add standalone VM to a hostpool?**
To add an existing standalone VM to an existing host pool:
First thing we need to do is connect to the VM. Then navigate to control panel. Check for AVD agents and uninstall them, including the RD agent, RD agent bootloader, infrastructure agent, Geneva agent, and SxS network stack.
Download the AVD agents from the Microsoft public article. Install the rd agent bootloader followed by the rd agent installer.
When installing the rd agent, a registration key will be needed to register it to the host pool.
The registration key can be found or generated from the host pool.
After successful installation of the agent, the VM should be added to the host pool.

**What are the deployment steps of Entra ID?**
To deploy Entra ID based Azure Virtual Desktop, first create a resource group. Under the resource group, create a virtual network (vnet). After that, create a nat gateway and associate it with the subnet.
A change was introduced on March 31, 2026 which by default sets the vnet to private. To allow public access, we need to create nat gateway.
Next, create a host pool, followed by creating a workspace. Then create a virtual machine. After that, create users and assign users to the application assignment.
Finally, assign roles to the username, which includes desktop virtualization user and virtual machine user login. These are called RBAC rules.
Note: In Entra joined scenario, below RDP property needs to be added in the RDP property in the host pool: enablerdsaadauth:i:1
This completes the deployment of Entra ID based Azure Virtual Desktop.

**What is a Tenant?**
A Tenant represents an organization in Azure AD. It is a dedicated Azure AD service instance that an organization receives and owns when it signs up for Microsoft cloud services such as Microsoft Azure, MS Intune, and MS 365. Each AD tenant is different from the other tenant.
**What are the requirements for tenant setup?**
An Azure subscription (active account)
Azure Active Directory (AAD) Tenant ID
Global administrator account within the Azure Active Directory tenant

**What is the role required for Start VM on connect?**
The role required is:
Desktop Virtualization Power On Contributor
It can be setup from azure portal or powershell/cli
This role is assigned at the subscription level.
helps reducing cost by enabling users to turn on session host(VM) only when they need.


**Which RDP property needs to be added in Entra joined scenario? Where can we add it from?**
In Entra joined scenario, the RDP property enablerdsaadauth:i:1 needs to be added.
It can be added in the RDP property section of the host pool.

**HEARTBEATS**
What is duration of stack heartbeat?
Every 1 second
What is duration of agent heartbeat?
Every 30 seconds
What is the default heartbeat?
1000 milliseconds (1 second)
What is the duration of heartbeat misses when it is considered unhealthy?
Missing 8 heartbeats → session becomes unhealthy

**What is AVD & its functions?**
Azure virtual desktop is a desktop & application virtualization service which runs on Azure.
AVD Function
Full Windows Experience
AVD delivers a full windows experience with Windows 11 or Windows Server.
Single & Multi-Session Compatibility
You can assign a machine to a single user by using single session or use multi-session for scalability.
RemoteApp
Offer full desktop or use RemoteApp to deliver individual apps.
Scalability
Scalable & flexible environment could be created.

**What are the pre-requisites of AVD?**
Pre-requisites for creating AVD
An Azure account with an active subscription
Supported identity provider (Entra ID, AD)
A supported operating system for session host VM
Network connectivity
Appropriate licenses
Windows app

**What are AVD agents?**
List of AVD agents:
RD Agent Boot Loader - The agent bootloader is the executable that loads the agent.
Remote Desktop Services SxS Network Stack - Responsible for maintaining connection with the gateway and broker service and listens for incoming connection requests.
RDS Infrastructure Agent - Responsible for communication between AVD service (gateway and broker) and VM.
RDS Infrastructure Geneva Agent - It is a monitoring agent which monitors the health of other agents.


**What are two-type of AVD deployment?**
Microsoft Entra: session hosts are joined directly to Entra ID
Hybrid Active Directory: session hosts are joined to on-premises AD and synced with Entra ID

**What are the RBAC roles for AVD?**
Desktop Virtualization - User
Virtual Machine User Login

**What is diff between AVD & RDS?**
RDS - Session-based or virtualization-based deployment
AVD - Tenant based
RDS - Session collection
AVD - Host pool
RDS - Published desktop
AVD - Desktop app group
RDS - Published remote apps
AVD - Remote app group
RDS - Windows Server OS is used only for hosting session host role
AVD - Can use client OS (single-session/multi-session) & server OS
**How AVD is different from RDS**
AVD:
Image composition
SAC releases only (Semi-Annual Channel)
Windows desktop search optimised for multi-session mode
Windows Defender optimised for multi-session mode
No Server Manager
No support for single box deployment
Inbound RDP ports are not mandatory

**What is load balancing in AVD? How many types of it?**
Load balancing distributes user sessions across session hosts in a host pool.
Types of load balancing
Breadth first
It aims to evenly distribute new user sessions on session hosts in a host pool. You don’t have to specify a maximum session limit.
Depth first
It keeps starting new user sessions on one session host until the maximum session limit is reached.

**How many types of AVD hostpool?**
There are two types of AVD host pool: Personal and Pooled.
Personal
Each session host is assigned to an individual user. Personal host pools provide dedicated desktop to end users that optimize environments for performance and data separation.
Pooled
User sessions can be load-balanced to any session host in the host pool. There can be multiple different users on a single session host at the same time. Pooled host pools provide a shared remote experience to end users, which ensures lower cost and greater efficiency.

**What is hostpool?**
A host pool is a collection of one or more identical virtual machines called session hosts that deliver desktops and applications to users.

**What is workspace?**
A workspace is a logical grouping of application groups. Each application group must be associated with a workspace for users to see the desktops and applications published to them. An application group can only be assigned to a single workspace.

**What is reverse connect? What is forward connect?**
Reverse Connect
AVD uses reverse connect transport using outbound connectivity to the AVD infrastructure (broker service and gateway) over HTTPS (443) connection.
Forward Connect
It requires an inbound 3389 port to be opened on the RD tenant (session host). The session host receives an incoming request over the RDP port (3389).


