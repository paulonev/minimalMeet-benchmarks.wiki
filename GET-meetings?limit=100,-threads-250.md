### Test execution plan
- Threads: 250 (clients)
- Ramp up time: 30s (time delay to reach 250 threads)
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
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/2e198ca7-4e5e-465c-8564-6d318e86b643) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/3e7188b2-ec1d-4ce7-add1-07581dc300a4) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/0caa5263-de39-4c64-9e05-cc8fb632948a)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/db7090b4-717b-499f-811d-0feaeb43b5c8) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/ad5969cb-0383-4e7c-b204-63878d92815f)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/2172975b-f06a-46bf-91ca-3a5c19e11145)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/a55f2f23-734d-42f9-919e-36982ac14386) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/c8f8e173-febc-4f0b-89bf-bf50ba51f693) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/49ca3ef8-0e87-43ef-b28f-9eb4f2ece978) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/da93e420-e564-414d-99b9-397f80062702) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/bfdeb0c2-733c-40a2-95a6-88103cee140d) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/1154c429-5cf5-46aa-920b-41a3e9d9eb2c) |