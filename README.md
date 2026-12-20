# SNHU CS-305: Software Security

This repository contains my portfolio artifact for **CS-305: Software Security** at Southern New Hampshire University: the **Artemis Financial Practices for Secure Software Report** (`CS 305 Project Two.docx`). This report connects security design decisions, implementation, and verification for a Spring Boot web application.

---

## Course Reflection

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

**Artemis Financial** is a financial services company whose software handles sensitive client data and therefore requires strong security controls around data integrity, confidentiality, and secure communication. The company needed a vulnerability assessment and practical remediation plan to identify weaknesses in its software stack and dependencies, implement stronger cryptographic protections (including SHA-256 checksum verification and HTTPS/TLS configuration), and refactor legacy code to follow secure coding practices.

### What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

I did well at combining automated dependency scanning with manual code review—connecting concrete findings (such as UTF-8 encoding handling, checksum formatting, and hardening recommendations around certificates and keystore secrets) directly back to Artemis Financial's business risk. Coding securely matters because a single overlooked flaw can expose sensitive customer data or allow unauthorized modification of records. For a company, strong software security protects customer trust, maintains regulatory compliance, and reduces the long-term financial and reputational cost of security incidents.

### Which part of the vulnerability assessment was challenging or helpful to you?

Using **OWASP Dependency-Check** alongside a manual code review was especially helpful because it showed how quickly third-party library vulnerabilities can enter an otherwise functional project. The most challenging part was balancing thoroughness with clarity—making sure every technical finding was not only accurate, but also clearly explained and backed by actionable remediation steps rather than just a raw list of warnings.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased security layers using a defense-in-depth approach:
- **Dependency management** via automated OWASP Dependency-Check scanning in Maven.
- **Data integrity** through implementing a **SHA-256** checksum verification feature on the `/hash` endpoint.
- **Transport security** by configuring and verifying **HTTPS/TLS** certificates using Java `keytool`.
- **Hardening recommendations** for handling UTF-8 encoding, checksum formatting, certificates, and keystore secrets.

In future projects, I would continue pairing automated scanners (like OWASP Dependency-Check and static analysis tools) with targeted manual code reviews and established guidance such as the **OWASP Top 10** to prioritize risks and choose appropriate mitigations.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I verified functionality by testing the Spring Boot application's `/hash` endpoint directly to confirm that the SHA-256 checksum output worked as expected, and I validated the HTTPS certificate setup using Java `keytool` output. After refactoring, I re-ran verification checks—combining manual code review of edge cases (like character encoding and formatting) with dependency and functional testing—to confirm that fixing one issue did not introduce new vulnerabilities or regressions.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

- **Maven & OWASP Dependency-Check** for identifying vulnerable third-party dependencies early in the build lifecycle.
- **Spring Boot & Java `keytool`** for implementing REST endpoints and managing SSL/TLS keystores and certificates.
- **Cryptographic hashing (SHA-256)** and consistent **UTF-8 encoding** for reliable data integrity checks.
- **Structured manual code review**, checking both logic and security hardening details (such as secret management and input handling).

### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

From this repository, I would highlight `CS 305 Project Two.docx` to demonstrate my ability to go beyond theory: identifying security risks for a realistic client scenario, justifying technical recommendations (like selecting SHA-256), implementing and verifying working security features in **Spring Boot**, validating HTTPS configuration with `keytool`, and documenting a thorough manual code review with practical hardening steps.
