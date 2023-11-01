### Test execution plan
- Threads: 250 (clients)
- Ramp up time: 30s (time delay to reach 250 threads)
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
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/44e76b04-1012-4df7-a644-bdb5540437c1)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/80dba66a-4244-421d-9516-e299abc28f02) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/d28000ce-1cfa-462b-b48d-28e428aefbe0) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/a61543d3-7625-42f2-8953-17ab2d65c09b) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/03646a84-5f75-453f-abca-0f8d08f9ffb4) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/5f2b7e28-be12-4920-aaa9-b190759b6a41)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/ccd92155-5774-42dc-993b-6f3342921b0a) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/e00b4236-6a23-4bc3-b312-872ac7d50141) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/5c29c986-eb6a-4d61-8c9a-a19033289a4a) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/91536650-cbe1-4d8c-906d-0cfeaebf054d) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/e701155a-c5aa-45ce-a143-b1ea0083028c) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/9a6351d3-23d3-478e-be2a-d775f54e8ae7) |