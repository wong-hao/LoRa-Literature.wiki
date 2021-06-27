1. 关键词: Resource Allocation 、 Parameter control 、Runtime、Energy effiency、Schedule
2. Non-lorawan: (自主设计MAC层的暂不考虑)：
- Improving Reliability and Scalability of LoRaWANs Through Lightweight Scheduling: Energy model、confirmed message(retransmission)
- RT-LoRa: A Medium Access Strategy to Support Real-Time Flows Over LoRa-Based Networks for Industrial IoT Applications
- Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network: channel、Path model
与LoRaWAN中的ADR有关：ADR+、Probing等
与downlink有关
与数学模型、仿真有关
实现的有:
- Runtime Control of LoRa Spreading Factor for Campus Shuttle Monitoring
- DyLoRa: Towards Energy Efficient Dynamic LoRa Transmission Control 
- Enhanced ADR for LoRaWAN networks with mobility
- Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network

3. 纯ADR改进 (link-level / locally)：
- ADR+: Path model、collusion
- Proposal of Adaptive Data Rate Algorithm for LoRaWAN-based Infrastructure:

4. Cell-level (region): 
- Poster: A Fair Adaptive Data Rate Algorithm for LoRaWAN: SF
- Power and spreading factor control in low power wide area networks: collusion、channel
- A Novel Collision-Aware Adaptive Data Rate Algorithm for LoRaWAN Networks: collusion、Nbtrans
- High Reliability in LoRaWAN：Nbtrans
- Towards Energy-Fairness in LoRa Networks: collusion、channel、muti-GW、energy model
- Modeling Communication Reliability in LoRa Networks with Device-level Accuracy: collusion、muti-GW、capture effect、Path model
- Evaluating LoRa Energy Efficiency for Adaptive Networks: From Star to Mesh Topologies: Path model、Energy consumption
- Scalability Analysis of Large-Scale LoRaWAN Networks in ns-3: collusion
- Optimal Configuration of LoRa Networks in Smart Cities: collusion、muti-GW、path model、capture effect
- Fair Adaptive Data Rate Allocation and Power: capture effect、collusion
- EXPLoRa EXtending the Performance of LoRa by suitable spreading factor allocations: collusion、muti-GW、path model

5. - 启发式算法heuristic algorithm
   - 具体方法涉及到信道建模 (高斯白噪声AGWN、瑞利衰落Rayleigh fading)，判断条件有sensitivity(SNR、Receive power)、capture effect
少部分涉及到nbtrans参数
   - 评估时有Packet Error Rate、Packet Extraction Rate、Bit Error Rate、Packet Delivery Rate、Energy consumption等简单的，也有Energy Efficiency这种综合的