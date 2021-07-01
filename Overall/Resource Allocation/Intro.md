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
   - Improving Reliability and Scalability of LoRaWANs Through Lightweight Scheduling: Energy model、confirmed message(retransmission)
   - RT-LoRa: A Medium Access Strategy to Support Real-Time Flows Over LoRa-Based Networks for Industrial IoT Applications

### 3 纯ADR改进 (link-level / locally)：
1. ADR+: Path model、collusion
2. Proposal of Adaptive Data Rate Algorithm for LoRaWAN-based Infrastructure:

### 4 Cell-level (region): 
1. Poster: A Fair Adaptive Data Rate Algorithm for LoRaWAN: SF
2. Power and spreading factor control in low power wide area networks: collusion、channel
   - Optimal Configuration of LoRa Networks in Smart Cities: collusion、muti-GW、path model、capture effect
   - Fair Adaptive Data Rate Allocation and Power: capture effect、collusion
   - EXPLoRa EXtending the Performance of LoRa by suitable spreading factor allocations: collusion、muti-GW、path model
3. A Novel Collision-Aware Adaptive Data Rate Algorithm for LoRaWAN Networks: collusion、Nbtrans
4. High Reliability in LoRaWAN：Nbtrans
5. Towards Energy-Fairness in LoRa Networks: collusion、channel、muti-GW、energy model
6. Modeling Communication Reliability in LoRa Networks with Device-level Accuracy: collusion、muti-GW、capture effect、Path model
7. Evaluating LoRa Energy Efficiency for Adaptive Networks: From Star to Mesh Topologies: Path model、Energy consumption
8. Scalability Analysis of Large-Scale LoRaWAN Networks in ns-3: collusion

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