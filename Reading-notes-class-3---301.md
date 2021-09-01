Harrison Evans
9/1/21


_**What is Active Directory?**_

“Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks. It was introduced in Windows 2000, is included with most MS Windows Server operating systems, and is used by a variety of Microsoft solutions like Exchange Server and SharePoint Server, as well as third-party applications and services.

* _**Active Directory Domain Services (AD DS)**_ – the core Active Directory service used to manage users and resources.
* _**Active Directory Lightweight Directory Services (AD LDS)**_ – a low-overhead version of AD DS for directory-enabled applications.
* **_Active Directory Certificate Services (AD CS)_** – for issuing and managing digital security certificates.
* _**Active Directory Federation Services (AD FS)**_ – for sharing identity and access management information across organizations and enterprises.
* **_Active Directory Rights Management Services (AD RMS)_** – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)

_**Fundamental Active Directory features and capabilities include:**_

* _**A schema**_ that defines the classes of objects and attributes contained in the directory.
* **_A global catalog_** that contains detailed information about every object in the directory.
* _**A query and index**_ mechanism that allows users, administrators, and applications to efficiently find directory information.
* _**A replication service**_ that disseminates directory data across the network.”


“The Active Directory schema supports various types of objects like User, Group, Contact, Computer, Shared Folder, Printer, and Organizational Unit, along with a set of descriptive attributes for each object. For example, User Object attributes include information like the user’s name, address, and telephone number.
Active Directory makes use of other security and networking protocols including LDAP (Lightweight Directory Access Protocol), DNS (Domain Name System), and Microsoft’s version of the Kerberos authentication protocol.”

_**Active Directory Domain Services Overview:**_

“Active Directory Domain Services is the primary Active Directory service. It is used to authenticate users and to control access to network resources. A server running AD DS is called a domain controller. Most Windows domain networks have two or more domain controllers; a primary domain controller and one or more backup domain controllers for resiliency. During login, users authenticate to a domain controller and are granted access to particular resources based on administratively defined policies.”

_**Active Directory Data Structures:**_

“Active Directory stores information about network users (names, phone numbers, passwords, etc.) and resources (servers, storage volumes, printers, etc.) in a hierarchical structure consisting of domains, trees, and forests.

* _**A domain**_ is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
* _**A tree**_ is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
* _**A forest**_ is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.”

_**Active Directory Benefits, **_

“Active Directory provides a variety of functional and business benefits, including:

* _**Security**_ – Active Directory helps businesses improve security by controlling access to network resources.
* _**Extensibility**_ – companies can easily organize Active Directory data to align with their organizational structure and business needs.
* _**Simplicity**_ – administrators can centrally manage user identities and access privileges across the enterprise, helping businesses simplify management and reduce operations expenses.
* _**Resiliency**_ – Active Directory supports redundant components and data replication to enable high availability and business continuity.”

_**Relationship to Azure Active Directory**_

“Azure Active Directory is Microsoft’s next-generation, cloud-based identity management solution used to control access to SaaS solutions like Microsoft 365 (Office 365), internally developed cloud apps running on Azure, as well as traditional enterprise applications and other on-premises resources. It adds support for just-in-time access controls, multi-factor authentication and passwordless technologies, native mobile-device management, and identity federation standards like SAML and Oauth2, among other capabilities.
CyberArk Identity integrates with both Active Directory and Azure AD and enables you to provide Single Sign-On, Multi-Factor Authentication, and Lifecycle Management capabilities for users stored in these directories.”

https://www.cyberark.com/what-is/active-directory/ 

https://docs.google.com/document/d/1RFQdRuqxcbiVkRZmrgc1EvraMMXsIjh08yYXZ2eKKgs/edit?usp=sharing 

as we proceed to dive into servers and domains active directory is a really importing foundational tool. knowing this really well will help us understand the server wold a bit more to say the least.
