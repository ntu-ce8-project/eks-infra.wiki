# Introduction

This capstone project aims to design, deploy, and manage a cloud-native retail store microservice architecture on a Kubernetes cluster, emphasizing observability and secure external access. The project demonstrates a comprehensive understanding of modern cloud technologies and best practices.

# Architecture

![architecture](https://github.com/ntu-ce8-project/eks-infra/blob/main/docs/diagrams/architecture.drawio.svg)

![image](https://github.com/ntu-ce8-project/eks-infra/blob/main/docs/images/architecture.png)

# Online Retail Store

| homepage | catalog |
| -------- | --------|
| ![homepage](https://github.com/ntu-ce8-project/eks-infra/blob/main/docs/images/homepage.png) | ![catalog](https://github.com/ntu-ce8-project/eks-infra/blob/main/docs/images/catalog.png) |


# SSL/TLS Certificates

These are the results after running the certification tests on our hostname `shop.sctp-sandbox.com`

## Using Let's Encrypt (Staging)

Certificates from Let's Encrypt (Staging) are not trusted. They are equivalent to using self-signed certificates.

| Results from SSL Labs | Results from SSL Tools |
| --------------------- | ---------------------- |
| https://www.ssllabs.com/ssltest/analyze.html?d=shop.sctp-sandbox.com | https://ssl-tools.net/webservers/shop.sctp-sandbox.com | 
| <img width="1002" alt="image" src="https://github.com/user-attachments/assets/c2eea12b-e5c4-42e2-882c-250659cd4872" /> | <img width="1170" alt="image" src="https://github.com/user-attachments/assets/cd49e79d-64df-4e55-a339-a1572ad04ef7" /> |

## Using Let's Encrypt (Prod)

Certificates from Let's Encrypt (Prod) are trusted.

| Results from SSL Labs | Results from SSL Tools |
| --------------------- | ---------------------- |
| https://www.ssllabs.com/ssltest/analyze.html?d=shop.sctp-sandbox.com | https://ssl-tools.net/webservers/shop.sctp-sandbox.com | 
| <img width="1002" alt="image" src="https://github.com/user-attachments/assets/c2eea12b-e5c4-42e2-882c-250659cd4872" /> | <img width="1170" alt="image" src="https://github.com/user-attachments/assets/cd49e79d-64df-4e55-a339-a1572ad04ef7" /> |