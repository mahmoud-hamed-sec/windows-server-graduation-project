# Windows Server Graduation Project

## Designing a Secure, Centralized & Highly Available Windows Server Infrastructure

### Project Overview
This project documents the design and implementation of a secure, centralized, and highly available Windows Server infrastructure for Alrowad Pharmaceuticals. The project demonstrates enterprise-grade Windows Server administration including Active Directory, Group Policy Objects (GPO), DNS/DHCP, IIS (Internet Information Services), Network Load Balancing (NLB), and Failover Clustering.

### Project Objectives
- Design a centralized Windows Server infrastructure for enterprise deployment
- Implement Active Directory domain services with proper OU structure
- Configure Group Policy Objects for centralized management and security
- Deploy DNS and DHCP services for network automation
- Implement IIS web servers with load balancing
- Configure Network Load Balancing for high availability
- Set up Failover Clustering for critical services
- Demonstrate enterprise infrastructure best practices

### Infrastructure Architecture

Internet -> Edge Firewall -> Core Switch
                    /      |       \
          AD-DC-01   AD-DC-02   Member Servers
          (DC)       (DC)       Web-01, Web-02, File-01
                                   (IIS)   (IIS)   (File)
                                        |     |      |
                                     NLB Cluster     |
                                        |             |
                                   Shared Storage  Backup

### Technologies Used

| Component | Technology | Purpose |
|-----------|------------|---------|
| Domain Controller | Windows Server 2022 | Active Directory, DNS, DHCP |
| Web Server | Windows Server 2022 + IIS | Web applications hosting |
| Load Balancing | NLB (Network Load Balancing) | High availability for web tier |
| Clustering | Failover Clustering | High availability for critical services |
| File Services | Windows Server 2022 | Centralized file storage |
| Group Policy | GPO | Centralized security & config management |
| PKI | AD Certificate Services | Certificate management |

### Repository Structure

windows-server-graduation-project/
├── README.md                      # Project documentation
├── docs/                          # Project documentation
│   ├── ad-design.md               # Active Directory design
│   ├── gpo-config.md              # Group Policy documentation
│   ├── dns-dhcp-setup.md          # DNS/DHCP configuration
│   ├── iis-deployment.md          # IIS web server setup
│   ├── nlb-config.md              # Network Load Balancing
│   └── failover-cluster.md        # Failover clustering guide
├── configs/                       # Configuration scripts
│   ├── ad-setup.ps1               # Active Directory setup script
│   ├── gpo-export.txt             # GPO backup/export
│   ├── iis-bindings.conf          # IIS site bindings
│   └── nlb-settings.conf          # NLB cluster settings
├── diagrams/                      # Architecture diagrams
│   └── infrastructure-diagram.png # Visual topology
└── screenshots/                   # Implementation screenshots
    ├── ad-users-computers.png
    ├── gpo-management.png
    ├── iis-manager.png
    └── failover-cluster.png

### Key Features Implemented

- Active Directory Domain Services with multi-DC design
- Group Policy Objects for centralized security policy
- DNS and DHCP services for automated IP management
- IIS web server deployment with multiple sites
- Network Load Balancing for web tier high availability
- Failover Clustering for critical services
- Secure remote access (VPN/RDS)
- Backup and disaster recovery planning

### Project Outcomes

- Enterprise-grade Windows Server infrastructure designed and documented
- Centralized identity management with Active Directory
- High availability for critical business services
- Secure remote access capabilities
- Complete documentation of infrastructure design and implementation

### LinkedIn Post (Video & Screenshots)
The project presentation document (17 pages) and implementation screenshots are available on Mahmoud's LinkedIn post:

**Direct post link:** https://www.linkedin.com/posts/mahmoud-hamed22_windowsserver-systemadministration-itinfrastructure-share-7503742058499645440-oz4i/

Download the document/screenshots from that post and upload them to this repo under screenshots/ or documents/.

### LinkedIn Profile
https://www.linkedin.com/in/mahmoud-hamed22

### CyberDefenders Profile
https://cyberdefenders.org/p/Mahmoud_Hamed

### License
This project is documented for educational and portfolio purposes.

---

**Author:** Mahmoud Hamed  
**LinkedIn:** [mahmoud-hamed22](https://www.linkedin.com/in/mahmoud-hamed22)  
**University:** Menoufia University - BSc Computers & Information (2027)  
**Training:** National Telecommunication Institute (NTI)

## Project document

- [Windows Server Graduation Project document (ws, 17 pages) on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7502433935415611393/)

