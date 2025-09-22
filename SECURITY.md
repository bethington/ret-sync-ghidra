# Security Policy

## Supported Versions

We provide security updates for the following versions of ret-sync for Ghidra:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in ret-sync for Ghidra, please report it responsibly.

### How to Report

**Do NOT report security vulnerabilities through public GitHub issues.**

Instead, please report security vulnerabilities by:

1. **Email:** Contact the maintainers privately
2. **Provide Details:** Include as much information as possible
3. **Allow Time:** Give us time to address the issue before public disclosure

### Information to Include

When reporting a security vulnerability, please include:

- **Type of vulnerability** (e.g., buffer overflow, injection, etc.)
- **Location** of the affected source code (file path, line numbers)
- **Step-by-step instructions** to reproduce the issue
- **Proof of concept or exploit code** (if available)
- **Impact assessment** of the vulnerability
- **Suggested fix** (if you have one)

### Response Timeline

- **Initial Response:** Within 48 hours of report
- **Status Update:** Weekly updates on progress
- **Resolution:** Target 90 days for fixes
- **Disclosure:** Coordinated disclosure after fix is available

### Security Considerations

ret-sync operates as a network service and handles connections from debuggers. Key security considerations include:

#### Network Security
- **Default Configuration:** Listens only on localhost (127.0.0.1)
- **Firewall:** Configure appropriate firewall rules
- **Remote Access:** Use VPN or SSH tunnels for remote debugging

#### Input Validation
- **JSON Parsing:** Validate all incoming JSON messages
- **Address Validation:** Sanitize memory addresses and offsets
- **Comment Content:** Sanitize comment text to prevent injection

#### Access Control
- **File Permissions:** Secure configuration files
- **Process Isolation:** Run with minimal required privileges
- **Debug Mode:** Disable debug output in production

### Best Practices for Users

1. **Network Configuration:**
   ```ini
   [INTERFACE]
   host=localhost    # Use localhost for local debugging only
   port=9100         # Use non-privileged ports (>1024)
   ```

2. **Firewall Configuration:**
   - Only allow connections from trusted sources
   - Use specific IP ranges rather than allowing all (0.0.0.0)
   - Monitor connection logs for suspicious activity

3. **Secure Remote Debugging:**
   ```bash
   # Use SSH tunnel for remote access
   ssh -L 9100:localhost:9100 user@ghidra-host
   ```

4. **Configuration Security:**
   - Set appropriate file permissions on `.sync` config file
   - Don't include sensitive information in configuration
   - Use strong authentication for remote systems

### Known Security Considerations

#### Network Protocol
- **Plaintext Communication:** JSON messages sent in plaintext
- **No Authentication:** No built-in authentication mechanism
- **No Encryption:** Traffic not encrypted by default

#### Mitigation Strategies
- Use localhost-only configuration for local debugging
- Implement network-level security (VPN, SSH tunnels)
- Monitor network traffic for suspicious activity
- Regularly update to latest version

### Vulnerability Disclosure Policy

1. **Private Disclosure:** Report vulnerabilities privately first
2. **Investigation:** We investigate and develop fixes
3. **Coordinated Disclosure:** Public disclosure after fix is available
4. **Credit:** Security researchers credited unless they prefer anonymity
5. **Timeline:** 90-day disclosure timeline unless extended by mutual agreement

### Security Updates

Security updates will be:
- Released as soon as possible after fix development
- Clearly marked as security releases
- Accompanied by detailed security advisory
- Backported to supported versions when possible

### Contact Information

For security-related inquiries:
- **Primary Contact:** Project maintainers
- **Response Time:** Within 48 hours
- **Updates:** Weekly progress reports for active investigations

## Security Resources

- [OWASP Application Security](https://owasp.org/www-project-application-security-verification-standard/)
- [CVE Database](https://cve.mitre.org/)
- [GitHub Security Advisories](https://github.com/advisories)

Thank you for helping keep ret-sync for Ghidra secure!
