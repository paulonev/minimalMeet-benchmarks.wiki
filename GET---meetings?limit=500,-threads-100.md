### Test execution plan
- Threads: 100 (clients)
- Ramp up time: 30s (time delay to reach 100 threads)
- Execution time: 60s
- Endpoint `GET /meetings?limit=500` with sorting ascending by `BeginAt` at query level

### Metrics
1. Overall statistics (**Total Hits**, **Error Percentage**, **Average Resp. Time**, **Median Resp. Time**, **Resp. Time Percentiles**, **Transactions Throughput**)
2. Response Time Over Time (how avg resp time changes when Threads count increases)
3. Response Time Percentiles Over Time (how resp time percentiles change when Threads count increases)
4. Throughput (how many requests got processed)
5. Time vs Threads (how avg resp time change when Threads count increases)
6. Response Time Distribution (resp times by count)

| Metric | ASP.NET Core (Minimal) | Express.js |
| -------- | ------- | ------- |
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/590e0282-6719-4e9d-9a16-482dcf9190a6) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/7fabe007-9739-4155-96ea-3eb4e96bb681) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/a53ae101-0a28-4f4f-b506-c909f136f82e)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/c432412d-6052-47ce-846a-87d5efea9cec) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/c3c035a3-dbc4-4dd6-a518-01d07b2a4d03)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/55c42606-ec0b-457b-9378-b572fb8ee67a)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/787a10c8-ccb7-448b-862c-aae040688c19) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/bfa1197d-2fd2-492d-986f-caa6d30ef2c8) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/4aefb3b3-ceb1-442b-9cfa-e45801b35df5) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/5f8d787c-3aa5-404f-a5de-2324998a49e0) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/8e35fb0d-1ec7-44e7-8817-1fd5b3fe0985) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/72208302-a2f2-491c-aabc-10cfe9192db0) |