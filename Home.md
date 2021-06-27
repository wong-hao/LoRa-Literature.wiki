### 1 Summary
提出很多仿真工具

### 2 Error correction
关键词: collision 、 parallel
与SER、BER有关
与物理层有关
与SDR有关
与硬件有关
1. LoRa物理层 / pre-detection
2. 无线通信物理层 / pre-detection
   - PPR Partial Packet Recovery for Wireless Networks: soft decision、HARQ、hamming distance
3. 无线通信应用层 /post-detection
   - 纠错码 (Forward Error Correction) 
     - Dare: 节点额外编码、path model、ARQ、erasure channel
     - Code Combining-A Maximum-Likelihood Decoding: ARQ、soft decision (weighted packet)、max-likelihood、BSC
     - Beyond the Bits Cooperative Packet Recovery Using Physical Layer Information: spatial diversity
   - 检错码: 
     - Improving Loss Resilience with Multi-Radio Diversity in Wireless Networks: block-based mergy/combining、false positive、increment crc、HARQ
     - Packet Combining in Sensor Networks: Cooperative diversity/Communication (Packet Merging)、HARQ、burst error、Linear block code、Corrrection capacity of Hamming code
     - A Practical Implementation of an Improved Packet Combining Scheme for Wireless Sensor Networks: Cooperative communication、MIMO、transmission power、sensitivity
     - Practical packet combining for use with cooperative and non-cooperative ARQ schemes in resource-constrained wireless sensor networks: [Majority voting](https://en.wikipedia.org/wiki/Repetition_code) / [Repetition code1](http://www.inference.org.uk/mackay/itprnn/1997/l1/node6.html) / [Repetition code2](https://www.cnblogs.com/henjay724/p/8457391.html)、post-detection、second generator polynomial、tradARQ/tradARQC、adaptive、coding gain/diversity gain
4. 信道建模: Gilbert-Elliot model (Burst error model)、Frame erasure channel / Bit Binary symmetric channel (BSC)、Friis Free Space model
   - 
### 3 Channel Coordination \ Resource Allocation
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

### 4 Security
与LoRaWAN有关: 入网、秘钥等
大多数没有实验，有也很水

### 5 注意点
1. References
2. Citations
3. Related Works:
   - 与LoRa无关，但在WSN等通用网络里的技术

### 6 Bibliographic
