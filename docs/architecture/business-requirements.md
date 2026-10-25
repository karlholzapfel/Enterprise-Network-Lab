# Business Requirements
## 0. Terms

The Company: Northstar Financial
Branch: A physical location of Northstar Financial which may contain multiple types of offices.
Bank: Any branch of Northstar Financial which conducts banking operations
Corporate: The corporate offices at the Lakeland branch which are NOT involved in banking operations. 
Headquarters: The combined corporate offices AND the banking operation in the Lakeland branch.

Customer: Any person or organization requesting or receiving services from Northstar Financial
Member: A customer who has an active, inactive, or closed account with Northstar Financial
Employee: A person who works for Northstar Financial
User: An employee, member, customer, or any other person interacting with a device. 



## 1. Organization Overview

Northstar Financial Services is a wealth management company and banking institution. The primary activity of the company is banking and lending for members, providing savings and checking accounts, personal loans, and issuing credit cards. Members have access to services to process payments to businesses and execute transfers with other financial institutions. Furthermore, members have the options to buy and sell stocks or bonds, manage retirement funds, and have access to expert advice on investing and growing money. Customers do not need to be members to receive services which do not require accounts, such as cash checks.

Northstar is still a relatively small, local company operating in central Florida. There are approximately 305 employees within the entire operation across each of the business locations. There is a total of five locations currently in operation. The headquarters and central office are a single building in downtown Lakeland. This location functions as a bank branch as well as providing corporate operations - finance, IT administrators, and executive staff. The company's data center is in Plant City, housing the records of customers, transactions histories, and processing the transactional data for users with other entities. There are established Branch offices in Tampa and Orlando with a third branch recently opened in Jacksonville. Each one of these locations operates as a banking office and the offices of financial experts to provide advice to customers. 

The network for the company is crucial for both employees and members, as nearly all of what we process is digital transactions. Customers may be residents of central Florida, but we help them process transactions and do business around the world. An outage for a single branch would mean all processes being performed at that location would be halted. An outage to the data center could result in transactions not being processed and interruptions in services to thousands of customers. Without the network, business comes to a standstill and customers become unable to access their own funds or assets. 



## 2. Site Requirements
### Headquarters

The headquarters in downtown Lakeland has approximately 150 users across all departments. These include corporate operations and the executive staff. Each branch has a small team of IT professionals, but the department administration is primarily located at the central office. The company's finance team is also located in the headquarters. Since the location also serves as one of the banking offices, there is also a dedicated staff of tellers, customer support, and financial advisors. Endpoints stationed at the teller desk require software to conduct banking and teller operations as well as verifying connectivity to the data center. Each teller is required to have their own login credentials and MFA to ensure integrity across all teller operations. Employees must authenticate using individual credentials and multifactor authentication where required. Access to applications and information must be restricted according to assigned job responsibilities.

Users here require dependable Internet connections and networks for both ends of the operations conducted here. Banking operations handling member transactions must be logically isolated from corporate administrative operations. Traffic between these environments must be restricted according to business need and security policy.
Internal business communications must remain available during a data-center service interruption.

VLANs need to be provisioned for the departments for compliance and privacy purposes - IT does not need to have access to the personnel records, HR does not need to see the financial statements of the company, etc. Traffic between banking operations, corporate operations, guest networks, and external networks must be inspected and restricted according to defined security policy.

The financial advisory department needs access to the banking and financial records of customers but does not need the ability to conduct teller transactions. They can with providing and filing forms for loans and investments. They have no need to alter a customer's bank accounts. They only need to be able to review a customer's records and help them make plans. 

The company's corporate financial business is conducted at the headquarters. The finance department, which includes the accounting department, requires access to the financial transactions of the headquarters and each branch. They need access to the records on loans, including those that are open, closed, delinquent, or defaulted for the company to make informed decisions on how to conduct business. They do not need direct access to customers' bank accounts or their personal information. They need access to records of any kind of investment the company has made with its holdings.

Human resources do not require access to any services that involve banking or telling or any other financial service. They also do not require access to any customer information. They have access to employee records can see payroll information. They also need access to any sort of HR software which may assist them in their daily operations, such as Workday. This may be a good platform to incorporate later.

IT administration is centralized in the headquarters, though each branch has a dedicated IT team for local and hardware issues. IT admins need access to network devices, both physically and logically. Servers, network devices, and anything else that is crucial for the daily operations of the company need to be stored in a secure location, preferably a closet with a lock. These rooms need a way of cooling, with alternating racks being an acceptable option for now. With enough future expansion, however, greater measures may become necessary. IT admins can access this room in the event a device fails and needs to be replaced. IT admins also need access to tools such as ScreenConnect to assist users in troubleshooting devices issues. They require dedicated workstations and phone lines to contact employees to assist them. A centralized, secure locker for passwords to elevate privileges on devices is used for IT to troubleshoot problematic network devices. 

Customer service requires dedicated workstations as well as individual phone lines for each employee. Phone lines can be virtual soft phones. Employees need access to customer files as well as transaction histories. They may also place hold on cards, accounts, and payments at the request of bank members. They may not conduct any banking transactions and do not have the ability to manipulate a customer's bank account. 

Guest wireless users must have Internet access, including access to Northstar's online banking services, while remaining isolated from internal company networks and other guest devices. 
A subnet for security cameras and any alarm systems must be included in the headquarters' topology with a dedicated DVR device capable of downloading and removing video files in case of a security event. Physical security systems, including surveillance cameras, recording systems, access-control systems, and alarm systems, must operate within a dedicated security network isolated from ordinary user endpoints. Authorized security personnel must be able to retrieve and export surveillance recordings following a physical security event.

### Branch Office

There are currently three branch offices - one in Tampa, one in Orlando, and a new one recently opened in Jacksonville. The Orlando and Tampa offices have approximately 50 employees at their locations, with the Jacksonville office having 35, but there are plans to grow this facility out. These are local bank offices with most of the employees being tellers and financial and loan advisors. Each location has a small team of customer support operatives and IT specialists, primarily focusing on helpdesk and L1 support. 
These locations do not operate independently but serve as local centers for members to deposit money, apply for loans, and seek in person financial advice without having to travel to the headquarters in another city. Each location keeps a small amount of physical money on hand for when members want it, but most of their dealings involve electronic payment which requires communications with the data center in Plant City to provide instant service. 

As one of the banking offices, there is a dedicated staff of tellers, customer support, and financial advisors. Endpoints stationed at the teller desk require software to conduct banking and teller operations as well as verifying connectivity to the data center. Each teller is required to have their own login credentials and MFA to ensure integrity across all teller operations. Employees must authenticate using individual credentials and multifactor authentication where required. Access to applications and information must be restricted according to assigned job responsibilities. 

The financial advisory department needs access to the banking and financial records of customers but does not need the ability to conduct teller transactions. They can assist with providing and filing forms for loans and investments. They have no need to alter a customer's bank accounts. They only need to be able to review a customer's records and help them make plans. 

A subnet for security cameras and any alarm systems should be included in each branche's topology with a dedicated DVR device capable of downloading and removing video files in case of a security event. Physical security systems, including surveillance cameras, recording systems, access-control systems, and alarm systems, must operate within a dedicated security network isolated from ordinary user endpoints. Authorized security personnel must be able to retrieve and export surveillance recordings following a physical security event.

### Data Center

The data center located in Plant City is a digital storehouse containing the user information for members, records of financial transactions, and transactional databases which update with each payment and transfer processed by the company. This maintains the records of thousands of members' personal and financial information and the company's private records. The primary email server is also located here to allow for communication across the different branches. Approximately 20 employees work at this location as technical and admin users. Their jobs are to ensure ongoing access to data by company employees and members as needed to conduct daily business as well as monitor security from malicious users or technical failure. 

The data center must support secure storage and processing of:
- Member personally identifiable information (PII)
- Banking and account records
- Transaction histories
- Investment and retirement account information
- Corporate and employee records
- Application data
- Security logs
- Backups

The data center hosts infrastructure services for the headquarters and branch offices.
DHCP - All company locations must be able to obtain IP address configuration for authorized endpoints through centralized DHCP services hosted in the data center.
DNS - All sites can resolve required internal service names.
AAA - Network administration uses centralized authentication with a defined recovery mechanism.
NTP - Infrastructure devices maintain consistent timestamps.
Syslog - Network and security events are collected centrally.
Email - Authorized employees can communicate across company locations.
Applications - Branches can access centralized banking and business applications.
File services - Authorized employees can access shared corporate documents.

Access to data-center systems must be restricted according to application and job requirements. User endpoints must not receive unrestricted access to server networks. Administrative access must be limited to authorized IT personnel through designated management networks. End-user systems must access sensitive financial data through authorized applications and must not have direct access to backend databases unless explicitly required by their function.

A subnet for security cameras and any alarm systems should be included in the data center's topology with a dedicated DVR device capable of downloading and removing video files in case of a security event. Physical security systems, including surveillance cameras, recording systems, access-control systems, and alarm systems, must operate within a dedicated security network isolated from ordinary user endpoints. Authorized security personnel must be able to retrieve and export surveillance recordings following a physical security event.

#### Availability and Recovery Requirements
Data backup - Critical databases and business records must be backed up regularly.
Backup isolation - Backup copies must be protected from unauthorized modification and deletion.
Data recovery - Authorized administrators must be able to restore lost or corrupted data.
Service restoration - Critical services must be recoverable after equipment or software failures.
Recovery priorities - Transaction processing, authentication, and essential banking applications receive priority.
Recovery verification - Backup restoration procedures must be periodically tested.
Failure detection - Administrators must receive alerts when critical infrastructure or services fail.
Continuity - The company must have documented procedures for operating during service interruptions.

## 3. Business Network Requirements
### 3.1 Connectivity
**NET-BR-001:** Network infrastructure must use a dedicated management network.
**NET-BR-002:** Routing must automatically adapt when routed networks are added.
**NET-BR-003:** The addressing plan must support future sites without redesigning the network.
**NET-BR-004:** Internal communications must remain available during a data-center service interruption.
**NET-BR-005:** All sites can resolve required internal service names.
**NET-BR-006:** Authorized employees can communicate across company locations.
**NET-BR-007:** All company locations must be able to obtain IP address configuration for authorized endpoints through centralized DHCP services hosted in the data center.

### 3.2 Administration
**NET-BR-008:** IT administrators must manage devices through SSH only.
**NET-BR-009:** IT administrators must only access devices they have explicit permission to access.
**NET-BR-027:** IT administrators must only access files they have explicit permission to access. 

### 3.3 Segmentation
**NET-BR-010:** The corporate office network must be separate from the central bank office network.
**NET-BR-011:** Departments must be separated into VLANs.

### 3.4 Centralized Services
**NET-BR-012:** Users must access shared corporate services hosted in the data center.
**NET-BR-013:** The branch must access centralized DNS, authentication, logging, and application services.
**NET-BR-014:** Account records must be retrievable through application access by authorized employees. Modification must require a separate permission.
**NET-BR-015:** Transaction databases must be retrievable through application access by authorized employees. Modification must require a separate permission.
**NET-BR-016:** Branches can access centralized banking and business applications.
**NET-BR-017:** Network and security events are collected centrally.

### 3.5 Guest Access
**NET-BR-018:** Guest devices must not access internal resources.
**NET-BR-019:** Guest wireless users must have Internet access while remaining completely isolated from Northstar's internal networks and other guest clients.
**NET-BR-020:** Northstar's online banking service must remain accessible from the guest network.

### 3.6 Security 
**NET-BR-021:** Security controls must follow least privilege principles.
**NET-BR-022:** Physical security systems, including surveillance cameras, recording systems, access-control systems, and alarm systems, must operate within a dedicated security network isolated from ordinary user endpoints.
**NET-BR-023:** Authorized security personnel must be able to retrieve and export surveillance recordings following a physical security event.
**NET-BR-024:** Member identity information must be protected in compliance with GLBA and must be restricted according to application and job requirements. 
**NET-BR-025:** Network administration uses centralized authentication with a defined recovery mechanism.
**NET-BR-026:** Critical business databases must have protected, recoverable backups and mechanisms to maintain or restore service following infrastructure failures.



## 4. Security Requirements
### 4.1 Identity and Authentication
#### Employee Identities and Credentials
**NET-SEC-001:** Individual employees must be assigned a unique employee ID. They are responsible for making their own secret password for their credentials.
**NET-SEC-002:** An employee ID which has been used may not be reassigned to another employee.
**NET-SEC-003:** Employees must authenticate using their individually assigned credentials.
**NET-SEC-004:** Employees must not share credentials.

#### Multifactor Authentication
**NET-SEC-005:** Access to privileged administrative systems must require multifactor authentication where supported.
**NET-SEC-006:** Exceptions for systems not supporting MFA must be documented. 

#### Password Security
**NET-SEC-007:** Employee passwords must meet the organization's minimum length requirements, be checked against known compromised passwords, and support the use of password managers.

#### Centralized Authentication
**NET-SEC-008:** Employee and administrative authentication must be supported by centralized identity services. 

#### Workstation Sessions and Inactivity
**NET-SEC-009:** Employees must log out of their Employee ID whenever they complete work or leave their workstation unattended.
**NET-SEC-010:** A sleep timer must be implemented to log out employees who have been inactive after some time. Employees must reauthenticate before resuming session.
**NET-SEC-011:** When an employee authenticates using their own credentials, the workspace must their own specific session.
**NET-SEC-012:** Employees must end their session before another employee may start a new session.

#### Authentication Loggin and Failed Attempts
**NET-SEC-013:** Workstations must log who authenticates into them, as well as failed attempts, with user, device, timestamp, and outcome. 
**NET-SEC-014:** Authentication systems must limit repeated failed login attempts through rate limiting, temporary lockouts, or equivalent protections, while recording suspicious authentication activity.

#### Account Lifecycle Management
**NET-SEC-015:** When an employee's employment ends, their current session is terminated, all active credential logins are terminated, and login credentials are disabled immediately. 

#### Emergency Administrative Access
**NET-SEC-016:** Emergency administrative access must remain available when centralized authentication services are unavailable.
**NET-SEC-017:** Emergency credentials must be securely protected and restricted to designated administrators.
**NET-SEC-018:** All emergency administrative access must be logged and reviewed following use.


### 4.2 Authorization and Access Control
#### Role-Based Access Control (RBAC)
**NET-SEC-019:** Files, records, personal information, and other sensitive data must not spillover from one user session to another. 
**NET-SEC-020:** Employees must only have access to records specific to their role within the company.
**NET-SEC-021:** An employee's ID must have a specific designation to access records of that specific privacy level.
**NET-SEC-022:** An employee must have permission for tools specific to their role within the company. 
**NET-SEC-023:** Each role has a specific application central to their duties with their required permissions pre-configured.

#### Banking and Teller Permissions
**NET-SEC-024:** Bank accounts can only be manipulated by employees with "teller" permissions and can only be done through the teller application.
**NET-SEC-025:** Teller permissions include the ability to perform deposits, withdrawals, transfers, check cashing, and provide money orders.
**NET-SEC-026:** Transactions exceeding established financial thresholds must require approval from a separately authorized employee. 
**NET-SEC-027:** Teller tills must be assigned an employee ID with "teller" permission and only open to that employee's credential while they are logged in. 

#### Financial Advisory Permissions
**NET-SEC-028:** Financial advisor privileges must include the ability to review customer financial records, file financial documents, and conduct complicated financial analysis.

#### Corporate Finance and Human Resources Permissions
**NET-SEC-029:** Human resource privileges must include the ability to review and modify employee records. They must not have any access to customer-related files.

#### Customer Service Permissions
**NET-SEC-030:** Customer service permissions must include the ability to review customer transaction logs and personal information. They must not have any access to employee-related files. 

#### IT Administrative Privileges
**NET-SEC-031:** IT administrative privileges do not include the ability to modify the value in a member's account.
**NET-SEC-032:** IT administrators must not receive unrestricted access to customer financial information. Exceptional access must require documented authorization, be limited to the investigation or maintenance task, and be logged.
**NET-SEC-033:** IT admin permissions must be separated between levels of response based on situations.

#### Access Exceptions and Approval
**NET-SEC-034:** Employees may be specified for more than one set of privileges. 
**NET-SEC-035:** Access permissions must be assigned through predefined roles. Exceptions must require documented approval, have defined business justification, and be periodically reviewed.

#### Access Auditing and Accountability
**NET-SEC-036:** Access to all privileged systems must be auditable.
**NET-SEC-037:** Privileged administrative access must be assigned only to specifically authorized administrative identities and must be separated from ordinary employee access.
**NET-SEC-038:** Shared workstations must prevent a newly authenticated employee from accessing another employee's active sessions, locally stored credentials, or private workspace data.


### 4.3 Network Segmentation
#### Departmental Zones 
**NET-SEC-039:** Banking operations and corporate administrative systems must operate in separate security zones.
**NET-SEC-040:** Executive business applications and sensitive management information must only be accessible to authorized users and systems.
**NET-SEC-041:** Tellers must only have access to banking operations through teller specific applications.
**NET-SEC-042:** HR Department must only have access to employee records through HR specific applications.
**NET-SEC-043:** Customer service must only have access to customer records through customer service specific applications.

#### Guest Network Isolation
**NET-SEC-044:** The Guest network must operate in its own restricted security zone.
**NET-SEC-045:** The Guest network must not advertise devices to each other. 

#### Data Center and Infrastructure Segmentation
**NET-SEC-046:** End-user workstations must not establish direct connections to sensitive financial databases unless explicitly authorized.
**NET-SEC-047:** Network infrastructure management interfaces must only be accessible from authorized administrative networks.
**NET-SEC-048:** Infrastructure services and logging should be accessible only through the protocols and communication paths needed for their function.

#### Network Device Management
**NET-SEC-049:** Printers, scanners, and other shared peripheral devices must be isolated from sensitive security zones. Ordinary users may access approved device functions, while device administration must be restricted to authorized personnel.
**NET-SEC-050:** Privileged administrative access must be granted only to authorized personnel with a documented operational need. Temporary elevated privileges must expire when no longer required.

#### Physical Security Networks
**NET-SEC-051:** Surveillance systems must operate within dedicated security zones. Access to live feeds, recordings, exports, and administrative functions must be restricted according to assigned security responsibilities and location-specific permissions.
**NET-SEC-052:** Surveillance recordings must be securely retained and recoverable according to the organization's security and retention policies.

#### Inter-Zone Communication Policy
**NET-SEC-053:** Direct communication between branch endpoint networks must be denied unless explicitly authorized for a documented business purpose.
**NET-SEC-054:** Traffic between zones is denied unless explicitly permitted.
**NET-SEC-055:** Only the required sources, destinations, and services are authorized.


### 4.4 Data Protection
#### Data Classification and Handling
**NET-SEC-056:** Information must be classified under the appropriate sensitivity classification.
**NET-SEC-057:** Security classification: Public - Information approved for unrestricted public disclosure.
**NET-SEC-058:** Security classification: Internal - Nonpublic information intended for authorized Northstar employees.
**NET-SEC-059:** Security classification: Confidential - Sensitive business or personal information accessible only to employees and systems with an established business need.
**NET-SEC-060:** Security classification: Restricted - Highly sensitive information requiring explicitly authorized access, enhanced protection, and auditing.
**NET-SEC-061:** Employees must only be able to send or receive information as it pertains to their role and their authorization, as well as the authorizations of any recipients. 
**NET-SEC-062:** Exceptions may be made for employees to access information outside of the scope of their normal daily operations. These require documented approval, business justification, limited duration, and auditing.

#### Encryption in Transit
**NET-SEC-063:** Passwords must be protected in transit.
**NET-SEC-064:** Communications between applications and databases handling sensitive information must use authenticated, encrypted channels.
**NET-SEC-065:** Sensitive customer and employee information must be protected against unauthorized disclosure while transmitted across untrusted networks.

#### Encryption at Rest
**NET-SEC-066:** Confidential information must be stored in protected storage with encryption, and access control measures. Its information can only be retrieved by authorized applications and approved administrative or recovery processes. It must be audited.
**NET-SEC-067:** Restricted information must be stored in protected storage with encryption, and access control measures. Its information can only be retrieved with explicitly authorized access; document and audit exceptional access.
**NET-SEC-068:** Passwords must be securely hashed when stored
**NET-SEC-069:** All company-managed laptops must have encrypted hard drives.

#### Data Integrity
**NET-SEC-070:** Financial transactions must be accurate and consistent with auditable records. 
**NET-SEC-071:** Detection of accidental, malicious, or otherwise unauthorized data or balance modification must be implemented.
**NET-SEC-072:** Banking applications must prevent unauthorized modification of customer account information and financial balances. 

#### Backup Security and Data Recovery
**NET-SEC-073:** All backups must be encrypted.
**NET-SEC-074:** Backup deletion must follow approved retention schedules and require appropriate authorization, with exceptions documented and audited.
**NET-SEC-075:** Critical backups must be protected against unauthorized alteration or deletion, including actions performed through compromised production accounts.
**NET-SEC-076:** Encryption keys must be protected from unauthorized access and recoverable by designated personnel under controlled procedures.

#### Data Retention and Secure Disposal
**NET-SEC-077:** Northstar Financial must maintain documented data retention schedules based on information classification, business needs, and applicable legal and regulatory requirements.
**NET-SEC-078:** Information must be retained for its required retention period and securely disposed of when no longer required, unless an approved exception applies.
**NET-SEC-079:** Information subject to an active investigation, audit, litigation hold, or other preservation obligation must not be deleted until authorized for release.
**NET-SEC-080:** Archived information must remain protected by appropriate access controls and encryption throughout its retention period.
**NET-SEC-081:** Electronic records and retired storage devices containing sensitive information must be securely sanitized or destroyed before disposal or reuse.
**NET-SEC-082:** Data disposal activities involving Confidential or Restricted information must be authorized and auditable.
**NET-SEC-083:** Retention and disposal policies must apply to production information, archived records, and backup copies, accounting for their different recovery and preservation requirements.


### 4.5 Security Logging and Monitoring
#### Authentication and Access Logging
**NET-SEC-084:** All login attempts, successful and failed, must be logged. This includes the user, the device, a timestamp with date, and the outcome. 
**NET-SEC-085:** Successful login attempts on devices with unauthorized geolocation must raise an alert, when supported. 

#### Administrative Activity Logging
**NET-SEC-086:** Logs must be kept for changes to router, switch, and firewall configurations. Include who made the change and what changed, where supported. 
**NET-SEC-087:** Logs must be kept for permission modification, changes to privileged accounts, and use of emergency access login.

#### Network and Security Event Monitoring
**NET-SEC-088:** Logs must be kept for device warnings and device failures. 
**NET-SEC-089:** Security systems must record relevant denied connections, suspicious traffic patterns, and security policy violations at a level sufficient to support incident detection and investigation.

#### Sensitive Data Access Auditing
**NET-SEC-090:** Logs must be kept for access to sensitive data, including who viewed, deleted, exported, or modified it. 
**NET-SEC-091:** Logs must only be accessible to IT administrators, authorized security analysts, and auditors with a documented business need and the appropriate classification level for the log. 

#### Log Protection and Retention
**NET-SEC-092:** Security logs must be protected against unauthorized modification and deletion, including by administrators whose actions are recorded.
**NET-SEC-093:** Security-relevant events must be retained locally or through an approved intermediary during interruptions to centralized logging, subject to available storage and defined retention requirements. 
**NET-SEC-094:** Buffered events must be forwarded when connectivity is restored where supported.

#### Security Alerting and Incident Investigation
**NET-SEC-095:** Security monitoring systems must generate alerts for events indicating potential unauthorized access, security policy violations, data integrity threats, or critical service disruptions. 
**NET-SEC-096:** Security events from network devices, servers, applications, and authentication systems must be centrally collected and correlated to support threat detection and incident investigation.
**NET-SEC-097:** Network devices, servers, and security systems must maintain synchronized time to support accurate event correlation and incident investigation.
**NET-SEC-098:** Failure of a critical system to deliver expected security logs must be detectable and reported to authorized monitoring personnel.


### 4.6 Physical Security
#### Restricted Facility Access
**NET-SEC-099:** Only personnel working at the data center may have access to the building. Exceptions include approved visitors, vendors, facilities staff, and emergency responders under controlled procedures.
**NET-SEC-100:** Access to controlled entrances and restricted areas is managed by employee id badge readers. All card access is logged.
**NET-SEC-101:** The corporate offices at headquarters must only be accessible by corporate level employees. This is restricted by id badge. Exceptions include approved visitors and support personnel.

#### Network Equipment Protection
**NET-SEC-102:** All network closets are locked with a card reader. Authorized network/IT personnel and approved maintenance personnel have access to the closets. This is audited.
**NET-SEC-103:** Network devices are secured behind locked doors. Cables connecting the devices run through the walls and ceiling.
**NET-SEC-104:** Devices require physical protection appropriate to their location and risk.

#### Surveillance and Alarm Systems
**NET-SEC-105:** Logs for all access points are centralized in the data center. 
**NET-SEC-106:** CCTV logs can be exported by explicitly authorized physical security or investigative personnel.

#### Environmental Protections
**NET-SEC-107:** Appropriate code-compliant fire protection system in the event of a fire. 

#### Physical Security Monitoring and Incident Response
**NET-SEC-108:** Battery backups are provided for short term response for power outages. 



## 5. Infrastructure Service Requirements
**NET-SVC-014:** Infrastructure services must support administration, configuration, and troubleshooting by authorized IT personnel.
**NET-SVC-015:** Critical infrastructure services must be monitored for availability and operational failures, with service disruptions reported to authorized IT personnel.

### 5.1 IP Address Assignment and DHCP
**NET-SVC-001:** Devices receive valid network configurations from centralized DHCP services hosted at Plant City.
**NET-SVC-002:** Branches must be able to obtain addresses remotely.
**NET-SVC-003:** Backup DHCP services are provided by headquarters in the event the data center is unreachable. 

### 5.2 Domain Name Resolution (DNS)
**NET-SVC-004:** Employees and applications resolve internal service names reliably, with controlled external name resolution.
**NET-SVC-005:** Backup DNS services are provided by headquarters in the event the data center is unreachable.

### 5.3 Centralized Identity Services
**NET-SVC-006:** Centralized authentication and identity management for employees, administrators, and authorized services.
**NET-SVC-013:** Critical infrastructure services must support continued operation or controlled recovery during an interruption to the primary data center, according to established availability requirements. 

### 5.4 Time
**NET-SVC-007:** Consistent time across all sites, devices, servers, and logs.
**NET-SVC-012:** Backup time services may be provided by headquarters in the event the data center is unreachable

### 5.5 Logging
**NET-SVC-008:** Centralized collection and availability of operational and security events.
**NET-SVC-009:** Locations equipped with buffers for logs in the event the data center is unreachable.

### 5.6 Applications
**NET-SVC-010:** Availability of banking, customer service, HR, finance, and other business applications and their supporting databases.

### 5.7 Storage and Backup
**NET-SVC-011:** Centralized file storage, controlled access, backups, and restoration capabilities.



## 6. Availability and Operational Requirements
### 6.1 Service Availability and Business Continuity
**NET-OPS-001:** The web server hosting online banking options must always be available unless undergoing scheduled maintenance. 
**NET-OPS-002:** Teller services must remain available continuously. 
**NET-OPS-003:** IT administration and Security services must remain in operation continuously. 
**NET-OPS-004:** Customer service and HR services must remain available during business hours. 
**NET-OPS-005:** Critical authentication services must remain available to authorized personnel outside normal business hours.

### 6.2 Network Redundancy and Fault Tolerance
**NET-OPS-006:** Network connectivity to Plant City is routed through Lakeland in the event a branch's direct connection is down. 
**NET-OPS-007:** Secondary backup distribution switches are implemented at headquarters on the network in the event one distribution switch fails, the department may continue working. 
**NET-OPS-008:** Infrastructure service failover is managed by Lakeland Headquarters providing backup services.
**NET-OPS-009:** Routing protocols locate new routes, where existing, when primary route to destination is down.

### 6.3 Incident Response and Service Restoration
**NET-OPS-010:** Critical infrastructure failures and service disruptions must be detected and reported to authorized IT personnel.
**NET-OPS-011:** Operational incidents must be classified according to severity, affected services, and business impact.
**NET-OPS-012:** Incident response and escalation procedures must follow documented response targets based on incident priority.
**NET-OPS-013:** Critical services must be restored according to established recovery objectives, and successful restoration must be verified before an incident is closed.

### 6.4 Maintenance and Change Management
**NET-OPS-014:** Changes to the production and network infrastructure must be approved by authorized personnel before implementation.
**NET-OPS-015:** Scheduled updates and maintenance orders should be performed outside of business hours, when practical.
**NET-OPS-016:** Unscheduled updates or maintenance orders should be performed based on their scope and urgency. This includes expedited authorization and post-change review for emergencies.
**NET-OPS-017:** All changes must include documentation including what is being changed and why, who is requesting the change, approval status, affected systems, implementation details, and rollback procedures.
**NET-OPS-018:** A recoverable baseline appropriate to the system must be made prior to making a change in the production environment.
**NET-OPS-019:** Verification must be performed and documented after the change has been implemented.
**NET-OPS-020:** Failed changes must have a documented rollback or recovery procedure.

### 6.5 Configuration Management and Recovery
**NET-OPS-021:** Critical network infrastructure configurations must be backed up regularly and following approved changes.
**NET-OPS-022:** Configuration backups must maintain sufficient version history to identify and restore previously approved configurations.
**NET-OPS-023:** Configuration backups must be protected against unauthorized access, modification, and deletion.
**NET-OPS-024:** Similar infrastructure devices must follow documented configuration standards appropriate to their function and security requirements.
**NET-OPS-025:** Critical infrastructure must support restoration from an approved configuration backup following device failure, configuration corruption, or unsuccessful changes.

### 6.6 Performance and Capacity Monitoring
**NET-OPS-026:** Critical network connections must be monitored for bandwidth utilization, latency, packet loss, and other relevant performance indicators.
**NET-OPS-027:** Network infrastructure capacity must be reviewed periodically to identify resources approaching operational limits and anticipate future growth.
**NET-OPS-028:** Performance degradation affecting critical banking operations must be prioritized according to its operational impact.



## 7. Scalability Requirements
### 7.1 Branch Expansion
**NET-SCL-001:** The enterprise network must support the addition of new branch locations without requiring significant redesign of existing network infrastructure.
**NET-SCL-002:** New branches must be able to access authorized centralized services while maintaining established security and segmentation policies.
**NET-SCL-003:** Branch network deployments must follow standardized configurations and documentation procedures to support consistent expansion and maintenance.

### 7.2 User and Device Growth
**NET-SCL-004:** Network infrastructure must accommodate reasonable increases in employees, endpoints, and connected devices without significant degradation of critical business services.
**NET-SCL-005:** Network capacity must be evaluated before major increases in users, devices, or business operations.

### 7.3 Network Addressing and Segmentation
**NET-SCL-006:** The enterprise IP addressing scheme must reserve sufficient address space for anticipated expansion at existing and future locations.
**NET-SCL-007:** The network segmentation architecture must support the addition of new departments, VLANs, and security zones without disrupting existing business operations.
**NET-SCL-008:** Network routing must accommodate additional sites and subnets while maintaining reliable connectivity and manageable routing configurations.

### 7.4 Infrastructure and Service Expansion
**NET-SCL-009:** Centralized infrastructure must support the addition of new applications and services without requiring significant changes to the existing enterprise network architecture.
**NET-SCL-010:** Compute, storage, and network resources must be expandable to accommodate increasing business demand.
**NET-SCL-011:** Infrastructure expansion must preserve established security, availability, and operational requirements.


## 8. Version 1.0 Scope

### In Scope
#### Locations
Version 1.0 of the Northstar Financial Services Enterprise Network Lab implements three interconnected locations: Lakeland Headquarters, Plant City Data Center, and Tampa Branch Office.
Orlando and Jacksonville branch offices will be reserved for future expansion.

#### Infrastructure and Services
Version 1.0 demonstrates enterprise switching, VLAN segmentation, inter-VLAN routing, dynamic routing between locations, centralized infrastructure services, network access controls, and operational validation.
Plant City hosts primary infrastructure services, with secondary services at Lakeland Headquarters implemented where supported by the simulation environment.
The implementation includes documented network configurations, topology diagrams, addressing plans, and validation evidence.

#### Deferred Capabilities
Future releases may expand the network to Orlando and Jacksonville and introduce additional security monitoring, application infrastructure, high-availability systems, physical security integrations, and disaster recovery capabilities.
Production banking applications, financial transaction processing, and enterprise regulatory compliance validation are outside the scope of Version 1.0.

#### Implementation Limitations
Version 1.0 is being implemented using Cisco Packet Tracer. Technical capabilities are limited by the simulation environment.
Requirements that cannot be fully demonstrated will be documented as design considerations, implementation limitations, or future enhancements.
The project represents an educational enterprise network simulation and does not constitute a production banking environment.

## 9. Success Criteria
### 9.1 Network Connectivity
Version 1.0 must demonstrate reliable connectivity between Lakeland Headquarters, Plant City Data Center, and Tampa Branch Office.
Authorized inter-VLAN and intersite communication must function according to the approved network architecture and access control policies.
Dynamic routing must establish the expected network paths between implemented locations.

### 9.2 Infrastructure Services
Centralized DHCP, DNS, and other supported infrastructure services must operate successfully for authorized clients across the implemented network.
Secondary infrastructure services must be validated where supported by the simulation environment.

### 9.3 Security and Access Control
Network segmentation and access control policies must prevent unauthorized communication between security zones while permitting required business traffic.
Administrative access to network infrastructure must be restricted to authorized management systems and personnel.

### 9.4 Resilience and Recovery
The network must demonstrate recovery from selected simulated connectivity failures through available alternative paths.
Supported infrastructure service failover and configuration restoration procedures must be tested and documented.

### 9.5 Documentation and Validation
Version 1.0 must include documented network topology, VLAN and IP addressing plans, device inventory, relevant configurations, and validation evidence.
Validation records must identify test procedures, expected outcomes, observed results, and pass/fail status.
Any requirements that cannot be implemented or validated within Cisco Packet Tracer must be explicitly documented as limitations or deferred capabilities.