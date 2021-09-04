### 1 关键词
1. Resource Allocation
2. Parameter control
3. Runtime
4. Energy effiency
5. Schedule
### 2 Non-lorawan: (自主设计MAC层的暂不考虑)：
1. Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network
   
2. Improving Reliability and Scalability of LoRaWANs Through Lightweight Scheduling
   
3. RT-LoRa: A Medium Access Strategy to Support Real-Time Flows Over LoRa-Based Networks for Industrial IoT Applications
   
4. Leveraging fairness in LoRaWAN: A novel scheduling scheme for collision avoidance: 
   - TOA
5. Distributed Queueing-Based Random Access Protocol for LoRa Networks
6. Contact-Aware Opportunistic Data Forwarding in Disconnected LoRaWAN Mobile Networks
7. Runtime Control of LoRa Spreading Factor for Campus Shuttle Monitoring
   

### 3 纯ADR改进 (link-level / locally)：
1. DyLoRa: Towards Energy Efficient Dynamic LoRa Transmission Control
   
2. ADR+: 
   - Path model
   - collision
3. Proposal of Adaptive Data Rate Algorithm for LoRaWAN-based Infrastructure
4. Enhanced ADR for LoRaWAN networks with mobility
   
5. LoRa Transmission Parameter Selection: 
   - loss rate

### 4 Cell-level (region): 
1. Poster: A Fair Adaptive Data Rate Algorithm for LoRaWAN
   
2. Power and spreading factor control in low power wide area networks
   
3. Optimal Configuration of LoRa Networks in Smart Cities
   
4. Fair Adaptive Data Rate Allocation and Power
   
5. EXPLoRa EXtending the Performance of LoRa by suitable spreading factor allocations
   
6. A Novel Collision-Aware Adaptive Data Rate Algorithm for LoRaWAN Networks
   
7. LoRa Channel Characterization for Flexible and High Reliability Adaptive Data Rate in Multiple Gateways Networks
   
8.  Towards Energy-Fairness in LoRa Networks
   
9.  Modeling Communication Reliability in LoRa Networks with Device-level Accuracy
    
10. Evaluating LoRa Energy Efficiency for Adaptive Networks: From Star to Mesh Topologies
    
11. Scalability Analysis of Large-Scale LoRaWAN Networks in ns-3
    
12. Adaptive Data Rate for Multiple Gateways LoRaWAN Networks
    
13. LoRa Technology Demystified: From Link Behavior to Cell-Level Performance
    
14. Mathematical Model of LoRaWAN Channel Access: 
    - Aloha
    - path-loss
    - collision

---
- AI
1. Adaptive data rate control in low power wide area networks for long range IoT services

### 5 - 启发式算法heuristic algorithm
1. 信道建模
   - 对数距离路径损耗模型log-distance path loss model
   - 高斯白噪声AGWN
   - 瑞利衰落Rayleigh fading
   - Okumura-Hata model
2. 判断条件有sensitivity(SNR、Receive power)、capture effect
3. 少部分涉及到nbtrans参数
4. 评估时有
   - Packet Error Rate
   - Packet Extraction Rate
   - Bit Error Rate
   - Packet Delivery Rate
   - Energy consumption等简单的
  - 也有Energy Efficiency这种综合的

### 6 Deprecated