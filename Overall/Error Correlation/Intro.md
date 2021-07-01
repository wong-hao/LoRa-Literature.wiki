### 1 LoRa物理层 / pre-detection、pre-decoder
#### 1.1 关键词
1. collision
2. parallel
### 2 无线通信物理层 / pre-detection、post-decoder
1. PPR Partial Packet Recovery for Wireless Networks: partial、soft decision、HARQ、hamming distance
2. MRC 
### 3 无线通信应用层 /post-detection、post-decoder
#### 3.1 纠错码 (Forward Error Correction) 
1. Dare: Fountain code、path model、ARQ、erasure channel
2. Code Combining-A Maximum-Likelihood Decoding: ARQ、soft decision (weighted packet)、max-likelihood、BSC
3. Beyond the Bits Cooperative Packet Recovery Using Physical Layer Information: spatial diversity
4. Embracing Corruption Burstiness: Fast Error Recovery for ZigBee under Wi-Fi Interference: burst errpr、partial retransimission
5. From Rateless to Distanceless: Enabling Sparse Sensor Network Deployment in Large Areas: sparse、muti-path effect、Rateless code
#### 3.2 检错码: 
1. Combining for cooperative WLANs – A reality check based on prototype measurements:  spatial diversity、relay、Channel
State Information (CSI)、post-decoder
   - A Practical Implementation of an Improved Packet Combining Scheme for Wireless Sensor Networks: Cooperative communication、MIMO、transmission power、sensitivity
2. Practical packet combining for use with cooperative and non-cooperative ARQ schemes in resource-constrained wireless sensor networks: [Majority voting](https://en.wikipedia.org/wiki/Repetition_code) / [Repetition code1](http://www.inference.org.uk/mackay/itprnn/1997/l1/node6.html) = Spread Spectrum / [Repetition code2](https://www.cnblogs.com/henjay724/p/8457391.html)、post-detection、second generator polynomial、tradARQ/tradARQC、adaptive、coding gain/diversity gain、Channel State Information (CSI)
- Packet Combining in Sensor Networks: Cooperative diversity/Communication (Packet Merging)、HARQ、burst error、Linear block code、Corrrection capacity of Hamming code
    - Cooperative Communication in Wireless Networks: MIMO、Ad hoc、diversity、MIMO space-time codes、user-based
    - Cooperative Diversity in Wireless Networks: Efficient Protocols and Outage Behavior: MIMO、muti-path、fading channels、space diversity、relay channel、Repetition code、Hybrid ARQ
    - Improving Loss Resilience with Multi-Radio Diversity in Wireless Networks: block-based mergy/combining、false positive、increment crc、HARQ
    - Retransmission Error Control with Memory: ARQ (LoRaWAN: Type I HARQ)、FEC、modulo-2 sum、bit-error overlay、pattern of error、burst channel
- An Adaptive ARQ Scheme with Packet Combining for Time Varying Channels: number of transmissions、coding complexity at the transmitter
and decoding complexity at the receiver
### 4 信道建模
1. Gilbert-Elliot model (Burst error model)
2. - Frame erasure channel
   - Bit Binary symmetric channel (BSC)
3. Friis Free Space model
4. 评估时有: 
   - Coding gain
   - PDR
   - BER

### 5 Deprecated
1. FEDA: Fault-tolerant Energy-Efficient Data Aggregation in Wireless Sensor Networks
2. RideSharing: Fault Tolerant Aggregation in Sensor Networks Using Corrective Actions
3. Error Control Code Combining Techniques in Cluster-based Cooperative Wireless Networks