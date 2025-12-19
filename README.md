# 🛡️ Vulnerability Assessment Case Study  
**Focus:** Vulnerability Assessment · Risk Analysis · NIST SP 800-30


---

## 📌 System Description
The assessed system is a Linux-based server hosting a **MySQL database** that supports an e-commerce platform. The server is equipped with a high-performance CPU, significant memory resources, and a stable IPv4 network connection. It communicates with other internal systems and uses encrypted connections to protect data in transit.

---

## 🔍 Assessment Scope
The scope of this vulnerability assessment focused on **access controls and authentication mechanisms** protecting the database server. The assessment covered a defined three-month period and followed the risk analysis methodology outlined in **NIST SP 800-30 Rev. 1**.

---

## 🎯 Purpose of the Assessment
The database stores **critical business and customer data**, including:
- Orders and shipping information  
- Customer addresses  
- Transaction and payment data  

A compromise of this system could:
- Cause financial harm to customers  
- Disrupt business operations  
- Damage customer trust and brand reputation  
- Prevent the business from continuing normal operations

---

## ⚠️ Risk Assessment Summary

| Threat Source | Threat Event | Likelihood | Severity | Risk Score |
|--------------|-------------|------------|----------|------------|
| Former Employee | Obtain administrative access and manipulate or destroy data | Low | High | Moderate |
| Customer | Obtain, manipulate, or destroy sensitive company data | Low | Medium | Low |
| External Threat Actor | Disable store operations and steal customer PII | Medium | High | High |

The **external threat actor** represents the most significant risk due to both higher likelihood and severity.

---

## 🧠 Assessment Approach
Although the system exhibited open access and limited security controls, successful exploitation would require both awareness of these weaknesses and intent to abuse them. Internal and external threat sources were evaluated separately, with external actors assessed as the most probable and impactful threat.

---

## 🛠️ Recommended Remediation Strategy
To reduce risk and improve security posture, the following controls were recommended:

- Implement **Multi-Factor Authentication (MFA)** for database access  
- Enforce strong password standards and centralized credential management  
- Apply **role-based access controls (RBAC)** to limit privileges  
- Encrypt data in transit using **TLS** rather than legacy SSL  
- Restrict access using **IP allow-listing** for corporate locations  
- Establish continuous risk monitoring due to global threat exposure.

---

## 🎯 Key Skills Demonstrated
- Vulnerability assessment methodology  
- Risk scoring and threat modeling  
- Application of NIST SP 800-30  
- Access control evaluation  
- Security remediation planning  
- Clear security documentation  

---

## 📚 Conclusion
This assessment highlights how insufficient access controls can expose critical systems to both internal and external threats. By implementing layered security controls, enforcing least privilege, and continuously monitoring risk, the organization can significantly reduce the likelihood and impact of a successful compromise.
