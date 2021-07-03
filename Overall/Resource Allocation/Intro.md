### 1 关键词
1. Resource Allocation
2. Parameter control
3. Runtime
4. Energy effiency
5. Schedule
6. 非仿真实现的有:
- Runtime Control of LoRa Spreading Factor for Campus Shuttle Monitoring
- DyLoRa: Towards Energy Efficient Dynamic LoRa Transmission Control 
- Enhanced ADR for LoRaWAN networks with mobility
- Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network
### 2 Non-lorawan: (自主设计MAC层的暂不考虑)：
1. Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network: channel、Path model
2. Improving Reliability and Scalability of LoRaWANs Through Lightweight Scheduling: Energy model、confirmed message(retransmission)
3. RT-LoRa: A Medium Access Strategy to Support Real-Time Flows Over LoRa-Based Networks for Industrial IoT Applications: TOA
4. Leveraging fairness in LoRaWAN: A novel scheduling scheme for collision avoidance
5. Distributed Queueing-Based Random Access Protocol for LoRa Networks
6. Contact-Aware Opportunistic Data Forwarding in Disconnected LoRaWAN Mobile Networks

### 3 纯ADR改进 (link-level / locally)：
1. ADR+: Path model、collision
2. Proposal of Adaptive Data Rate Algorithm for LoRaWAN-based Infrastructure
3. Enhanced ADR for LoRaWAN networks with mobility
4. LoRa Transmission Parameter Selection: loss rate

### 4 Cell-level (region): 
1. Poster: A Fair Adaptive Data Rate Algorithm for LoRaWAN: SF
2. Power and spreading factor control in low power wide area networks: collision、channel
3. Optimal Configuration of LoRa Networks in Smart Cities: collision、muti-GW、path model、capture effect
4. Fair Adaptive Data Rate Allocation and Power: capture effect、collision
5. EXPLoRa EXtending the Performance of LoRa by suitable spreading factor allocations: collision、muti-GW、path model
6. A Novel Collision-Aware Adaptive Data Rate Algorithm for LoRaWAN Networks: collision、Nbtrans
7. High Reliability in LoRaWAN：Nbtrans
8. Towards Energy-Fairness in LoRa Networks: collision、channel、muti-GW、energy model
9. Modeling Communication Reliability in LoRa Networks with Device-level Accuracy: collision、muti-GW、capture effect、Path model
10. Evaluating LoRa Energy Efficiency for Adaptive Networks: From Star to Mesh Topologies: Path model、Energy consumption
11. Scalability Analysis of Large-Scale LoRaWAN Networks in ns-3: collision
12. Adaptive Data Rate for Multiple Gateways LoRaWAN Networks: Nbtrans
13. LoRa Technology Demystified: From Link Behavior to Cell-Level Performance: collision

### 5 - 启发式算法heuristic algorithm
1. 具体方法涉及到信道建模 (高斯白噪声AGWN、瑞利衰落Rayleigh fading)，判断条件有sensitivity(SNR、Receive power)、capture effect
2. 少部分涉及到nbtrans参数
3. 评估时有
   - Packet Error Rate
   - Packet Extraction Rate
   - Bit Error Rate
   - Packet Delivery Rate
   - Energy consumption等简单的
  - 也有Energy Efficiency这种综合的

### 6 Deprecated