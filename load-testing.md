# Load testing 

## k6

We use k6 because it integrates nicely with Grafana Cloud.

<img width="1846" alt="image" src="https://github.com/user-attachments/assets/4b54af67-1326-417b-9dd6-820a69e2824f" />

<img width="1841" alt="image" src="https://github.com/user-attachments/assets/c6655310-38ea-40aa-a4ab-4eac4626c4ac" />

## Locust

We use Locust to run load testing on the shop to stress test its performance under load.

<img width="1441" alt="image" src="https://github.com/user-attachments/assets/64300f95-81d5-4a35-8794-425909f97eed" />

## Running tests on http endpoints

While in development, we use a fake certificate so running the tests against the https endpoint will result in an `SSLError`. Here you can see all the requests have failed. This is why load testing is done against the http endpoint instead. Since the point is not to test the SSL certificates, there is no additional benefit to running tests on the https endpoints.

<img width="1454" alt="image" src="https://github.com/user-attachments/assets/432d6ee7-7b97-43de-a9e9-40f5cd493a78" />

<img width="1311" alt="image" src="https://github.com/user-attachments/assets/e8d5e450-dafd-4b4a-8481-233a662a2e3e" />
