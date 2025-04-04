# Certificate issuers

## Issuing fake certificates

As it takes time for the Cert Manager to communicate with the Certificate Issuer, the Ingress Controller will temporarily issue a fake certificate.

| Kubernetes Ingress Controller Fake Certificate | Site is not secure |
| -- | -- |
| <img width="546" alt="image" src="https://github.com/user-attachments/assets/21ead3ff-a7f4-4d8d-98f9-d13e1f1838d5" /> | <img width="1091" alt="image" src="https://github.com/user-attachments/assets/1659df7c-2335-466b-b0e4-37748866b0ac" /> |

## Issuing real certificates

| Certificate from Let's Encrypt | Site is secure |
| -- | -- |
| <img width="533" alt="image" src="https://github.com/user-attachments/assets/5b7e6d42-9734-42b7-9317-d28c889acf81" /> | <img width="1091" alt="image" src="https://github.com/user-attachments/assets/abfc3aee-9a1e-40e7-876b-e296a0c84d28" /> |

## Using Let's Encrypt (Staging)

<img width="440" alt="image" src="https://github.com/user-attachments/assets/6e4fc0bb-3a97-4764-9338-9ab40526c3c9" />

Certificates from Let's Encrypt (Staging) are not trusted. They are equivalent to using self-signed certificates.

| Results from SSL Labs | Results from SSL Tools |
| --------------------- | ---------------------- |
| https://www.ssllabs.com/ssltest/analyze.html?d=shop.sctp-sandbox.com | https://ssl-tools.net/webservers/shop.sctp-sandbox.com | 
| <img width="1002" alt="image" src="https://github.com/user-attachments/assets/c2eea12b-e5c4-42e2-882c-250659cd4872" /> | <img width="1170" alt="image" src="https://github.com/user-attachments/assets/cd49e79d-64df-4e55-a339-a1572ad04ef7" /> |

## Using Let's Encrypt (Prod)

<img width="470" alt="image" src="https://github.com/user-attachments/assets/91b5e76f-5957-440d-b51c-a6dd67dec634" />

Certificates from Let's Encrypt (Prod) are trusted.

| Results from SSL Labs | Results from SSL Tools |
| --------------------- | ---------------------- |
| https://www.ssllabs.com/ssltest/analyze.html?d=shop.sctp-sandbox.com | https://ssl-tools.net/webservers/shop.sctp-sandbox.com | 
| <img width="998" alt="image" src="https://github.com/user-attachments/assets/9899c552-7f21-4e82-80a6-0294f7bac22d" /> | <img width="1157" alt="image" src="https://github.com/user-attachments/assets/bfb81a64-6fb7-476e-822f-5b4e9abe3990" /> |
