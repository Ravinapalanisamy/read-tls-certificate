
Read a TLS Certificate

1. What I Did

- Inspected TLS certificates of three websites: Google, GitHub and Example.
- Used OpenSSL in Oracle Kali Linux.
- Checked certificate issuer and subject.
- Examined certificate validity dates.
- Checked Subject Alternative Names (SAN).
- Verified the certificate chain.
- Identified reasons why a certificate can become invalid.

2. How to See It

1. Open Oracle Kali Linux.
2. Open the terminal.
3. Run the OpenSSL commands.
4. Connect to the three websites using "openssl s_client".
5. View certificate details using "openssl x509".
6. Check the issuer, validity, SAN and verification result.
7. Open the websites in a browser and inspect their certificate details.

3. What I Learned

- Understanding TLS certificates.
- How HTTPS secures website connections.
- How to inspect certificates using OpenSSL.
- How to identify certificate expiry.
- Understanding Subject Alternative Names (SAN).
- How certificate chain verification works.
- Reasons for TLS certificate validation failure.

Result

Successfully learned how to inspect and verify TLS certificates using OpenSSL in Oracle Kali Linux.
# read-tls-certificate
TLS certificates
