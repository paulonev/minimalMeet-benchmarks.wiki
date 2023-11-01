### Test execution plan
- Threads: 100 (clients)
- Ramp up time: 30s (time delay to reach 100 threads)
- Execution time: 60s
- Endpoint `POST /meetings`

### Metrics
1. Overall statistics (**Total Hits**, **Error Percentage**, **Average Resp. Time**, **Median Resp. Time**, **Resp. Time Percentiles**, **Transactions Throughput**)
2. Response Time Over Time (how avg resp time changes when Threads count increases)
3. Response Time Percentiles Over Time (how resp time percentiles change when Threads count increases)
4. Throughput (how many requests got processed)
5. Time vs Threads (how avg resp time change when Threads count increases)
6. Response Time Distribution (resp times by count)

| Metric | ASP.NET Core (Minimal) | Express.js |
| -------- | ------- | ------- |
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/0eede83b-5401-4f0a-9c77-97847ddfc666)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/3b1bdc86-5042-4bb0-a42b-a38aaf7542c9) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/a8b61778-89e6-499f-8615-14c8bf8709d0) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/ec4a8d25-54f3-4deb-abdf-becd86dc9af4) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/0764f86a-cdd8-4054-b137-c6d2b36a4423) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/75725f36-d6ac-4457-8d8a-acd5c96e27a8)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/fe37dade-2fa6-4568-9ec4-86df841c02bd) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/87e313ca-2c02-4111-8ff0-2ca8b37b6ece) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/ab29f366-b99f-4d9f-9d68-4cb0cf4e5951) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/5832c2f1-7ee3-44b9-96ea-7b3731e96fcf) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/142b561e-29b0-4cb3-9900-aee5cfaaf6a2) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/f9692f21-c09b-4c88-ac82-b1ef7573a178) |