### Test execution plan
- Threads: 100 (clients)
- Ramp up time: 30s (time delay to reach 100 threads)
- Execution time: 60s
- Endpoint `GET /meetings?limit=100` with sorting ascending by `BeginAt` at query level

### Metrics
1. Overall statistics (**Total Hits**, **Error Percentage**, **Average Resp. Time**, **Median Resp. Time**, **Resp. Time Percentiles**, **Transactions Throughput**)
2. Response Time Over Time (how avg resp time changes when Threads count increases)
3. Response Time Percentiles Over Time (how resp time percentiles change when Threads count increases)
4. Throughput (how many requests got processed)
5. Time vs Threads (how avg resp time change when Threads count increases)
6. Response Time Distribution (resp times by count)

| Metric | ASP.NET Core (Minimal) | Express.js |
| -------- | ------- | ------- |
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/0bc3c012-872b-4bc4-88c4-28593db971d7)    | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/78c9b792-2a5b-4f5d-9d1d-6bdfe14cb3f3) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/af9eee8c-8f78-43a2-8827-e90df228bb7f)    | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/47dd5dc9-89a7-4e79-afbc-ad4a936c5cd3) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/654dfb4b-86cc-4a6e-9f95-d6a9cb187225)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/b4fbef8e-83d0-4055-80ee-7c4c33d2bc2f)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/6ec6382a-1542-4b0a-8d39-48404e227188) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/8845ec9b-f207-4105-b6f5-3c06f77db45c) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/e42b5c63-c6b3-45f2-b31c-7efe2f3d4568) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/07032fc2-c7c2-4a9f-beb7-386f9efc8bf6) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/987ba6d0-d61f-4f94-86df-cd8fe49dbd33) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/7cabc64a-6d35-4372-8dbf-0d93a3c518f9) |