### 1 Summary
提出很多仿真工具

### 2 Error correction
关键词: collision 、 parallel
与SER、BER有关
与物理层有关
与SDR有关
与硬件有关
应用层Dare: 节点额外编码

### 3 Channel Coordination \ Resource Allocation
关键词: Resource Allocation 、 Parameter control 、Runtime、Energy effiency、Schedule
本质是设计MAC协议 (与MAC层有关)
与LoRaWAN中的ADR有关：ADR+、Probing等
与downlink有关
与数学模型、仿真有关
实现的有:
- Runtime Control of LoRa Spreading Factor for Campus Shuttle Monitoring
- DyLoRa: Towards Energy Efficient Dynamic LoRa Transmission Control 
- Enhanced ADR for LoRaWAN networks with mobility
- Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network

Poster: A Fair Adaptive Data Rate Algorithm for LoRaWAN: SF
Proposal of Adaptive Data Rate Algorithm for LoRaWAN-based Infrastructure: 纯ADR改进
Power and spreading factor control in low power wide area networks: collusion、channel
A Novel Collision-Aware Adaptive Data Rate Algorithm for LoRaWAN Networks: collusion、Nbtrans
High Reliability in LoRaWAN：Nbtrans
Towards Energy-Fairness in LoRa Networks: collusion、channel、muti-GW、energy model
Modeling Communication Reliability in LoRa Networks with Device-level Accuracy: collusion、muti-GW

具体方法涉及到信道建模 (高斯白噪声AGWN、瑞利Rayleigh衰落)，判断条件有sensitivity(SNR、Receive power)、capture effect
少部分涉及到nbtrans参数

### 4 Security
与LoRaWAN有关: 入网、秘钥等
大多数没有实验，有也很水

### 5 注意点
1. References
2. Citations
3. Related Works:
   - 与LoRa无关，但在WSN等通用网络里的技术

### 6 Bibliographic
