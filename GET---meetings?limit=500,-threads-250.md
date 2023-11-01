### Test execution plan
- Threads: 250 (clients)
- Ramp up time: 30s (time delay to reach 250 threads)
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
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/a9b5f938-21dd-44e5-a22e-6979c2f52ef6) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/de012f7e-c610-47ad-810d-7292affff783) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/36889c41-bd91-4391-9240-8fe9f4a7b8ad)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/aaf4c62a-3f5d-450c-bfd0-68cbbbf9e02c) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/c9846f03-f4d5-4977-ab67-608b58ff3010)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/1dadf7f8-fc5a-4aac-909f-9a6a8dd897dd)  |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/bddea683-7067-433e-a378-7061b7f2d4b5) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/2c957713-a069-4f58-b6cd-b35c66c4f94c) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/86ba9e5b-488a-4205-8dec-a55503a8b824) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/75ec37bf-e820-4118-9396-04fbd088c6ee) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/bab0b39d-dfbf-432f-bbc8-bb2d9166a0d1) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/6aca5033-b953-47e9-8825-c002fefc35b3) |