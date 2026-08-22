ASHWANTH S-192512081
Comparative Portfolio: ZERO TRUST ARCHITECTURE

1. Objective

To analyze Zero Trust Architecture (ZTA) as an enterprise security model based on the principle of "Never Trust, Always Verify." The objective is to understand its security principles, components, access-control mechanisms, advantages, limitations and appropriate deployment scenarios for protecting enterprise networks, applications, devices and data.

2. Problem Statement

Modern enterprise networks are no longer restricted to a secure internal network. Employees access resources remotely organizations use cloud services, personal and mobile devices connect to enterprise systems and applications are distributed across environments.
Traditional perimeter-based security assumes that users and devices inside the network can be trusted. If an attacker compromises an account or internal device they may be able to move laterally and access additional resources.
Zero Trust Architecture (ZTA) addresses this problem by eliminating trust. Every user, device, application and access request must be verified before access is granted. Access is continuously evaluated according to identity, device security, resource sensitivity and other contextual factors.

3. Conceptual Overview
3.1 Zero Trust Architecture
Zero Trust is a security model where no user or device is automatically trusted regardless of whether it's inside or outside the enterprise network.
Its major principles are:
• Never trust always verify: Every access request must be verified.
• Least privilege: Users receive the access required for their work.
• Verification: Users and devices are continuously evaluated.
• Assume breach: The network is designed assuming that an attacker may already be present.
• Micro-segmentation: Critical systems are separated to reduce movement.
• Continuous monitoring: User, device and network activities are monitored.

3.2 Major Components
• Identity and Access Management (IAM): Manages user identities and permissions.
• Multi-Factor Authentication (MFA): Provides authentication beyond passwords.
• Device Security: Checks whether devices meet security requirements.
• Policy Engine: Evaluates access requests and determines whether access should be allowed.
• Policy Enforcement Point: Applies the access decision by allowing or denying access.
• Micro-Segmentation: Separates systems and resources into security zones.
• Continuous Monitoring: Monitors activities and detects behavior.

4. Comparative Analysis
Aspect Traditional Security Zero Trust Architecture
Trust Model Internal users may be trusted No trust
Authentication Mainly at login Continuous verification
Access Control Broad network access Resource-specific access
Privilege Wider access may be provided Least-privilege access
Device Verification Limited Security posture is checked
Lateral Movement Easier after compromise Restricted using segmentation
Remote Access Often VPN-based Identity and application-based
Monitoring Mainly perimeter-focused Continuous monitoring
Best Use Traditional fixed networks Modern cloud, remote and hybrid enterprises

5. Advantages and Limitations
Advantages Limitations
Strong identity-based security Complex implementation
Least-privilege access Higher initial cost
Reduces lateral movement Legacy system compatibility issues
Protects against compromised accounts Complex security policies
Supports cloud access May introduce performance overhead
Provides continuous monitoring Requires skilled security personnel

6. Recommended Deployment Strategy
Zero Trust should be implemented gradually:
1. Identify resources such as databases, applications and sensitive data.
2. Implement IAM and MFA for identity verification.
3. Verify device security before granting access.
4. Apply least. Remove unnecessary permissions.
5. Implement micro-segmentation for systems.
6. Enable monitoring of users, devices and applications.
7. Apply risk-based access according to user, device and security conditions.
8. Regularly. Update policies.
   
7. Recommended Deployment Scenarios
• Use Zero Trust when the organization has employees, cloud applications, mobile devices or hybrid infrastructure.
• Use MFA for accounts and sensitive applications.
• Use least privilege when users do not require network access.
• Use micro-segmentation to protect servers and databases.
• Use monitoring to detect unusual or suspicious activity.
• Use risk-based access when access requirements change according to user behavior, device security or threat level.

8. Security Policies
Identity Policy
Every user must have an identity and shared accounts should be avoided.
MFA Policy
MFA should be required for accounts and sensitive resources.
Least-Privilege Policy
Users should receive the permissions necessary for their work.
Device Security Policy
compliant and secure devices should access protected resources.
Segmentation Policy
Critical applications and databases should be isolated from network access.
Monitoring Policy
Authentication, access and security events should be continuously. Monitored.
Incident Response Policy
High-risk activity should trigger authentication, access restriction or investigation.

9. Conclusion
Zero Trust Architecture provides an approach to enterprise security by eliminating implicit trust. Of trusting users and devices based on their network location Zero Trust continuously verifies identities, devices and access requests.
The combination of MFA, privilege, device verification, micro-segmentation and continuous monitoring reduces unauthorized access and lateral movement.

Therefore Zero Trust is highly suitable, for enterprise, cloud, remote-access and hybrid environments providing stronger security while limiting the impact of compromised users or devices.
