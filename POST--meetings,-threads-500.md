### Test execution plan
- Threads: 500 (clients)
- Ramp up time: 30s (time delay to reach 500 threads)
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
| Overall statistics  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/25a52d10-e13c-400e-845e-7671829d963a)  | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/70d9a961-f75f-4e94-bb6c-d5ae2e148cdc) |
| Response Time Over Time | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/b3e0d320-803c-471b-85fd-978e37643acf) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/41ac1c90-8b5a-4bfa-8ab4-cb0780092098) |
| Response Time Percentiles Over Time   | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/482b8683-3b8a-4208-b2cb-fd6bccf1bbe5) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/2edfc544-f5ef-4cb7-9465-eb068e3ca6f3) |
| Throughput | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/0e3ebba6-dff8-437e-9999-05d235ff2d25) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/7bf075bc-5ae7-43b2-8b81-781a14a38fbd) |
| Time vs Threads | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/f074f42d-5852-492b-963f-5c293bed6e99) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/8ba4e866-a2cb-4694-9527-1a724c6467ee) |
| Response Time Distribution | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/5c8b6bfd-2374-4c4c-a194-9d195411370c) | ![image](https://github.com/paulonev/minimalMeet-benchmarks/assets/32136043/99cefc3a-64c4-40d2-82c8-6f3da78394d8) |