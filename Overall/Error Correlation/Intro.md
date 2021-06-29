### 1 LoRa物理层 / pre-detection
#### 1.1 关键词
1. collision
2. parallel
### 2 无线通信物理层 / pre-detection
   - PPR Partial Packet Recovery for Wireless Networks: partial、soft decision、HARQ、hamming distance
### 3 无线通信应用层 /post-detection
#### 3.1 纠错码 (Forward Error Correction) 
1. Dare: Fountain code、path model、ARQ、erasure channel
2. Code Combining-A Maximum-Likelihood Decoding: ARQ、soft decision (weighted packet)、max-likelihood、BSC
3. Beyond the Bits Cooperative Packet Recovery Using Physical Layer Information: spatial diversity
4. Embracing Corruption Burstiness: Fast Error Recovery for ZigBee under Wi-Fi Interference: burst errpr、partial retransimission
5. From Rateless to Distanceless: Enabling Sparse Sensor Network Deployment in Large Areas: sparse、muti-path effect、Rateless code
#### 3.2 检错码: 
1. A Practical Implementation of an Improved Packet Combining Scheme for Wireless Sensor Networks: Cooperative communication、MIMO、transmission power、sensitivity
2. Practical packet combining for use with cooperative and non-cooperative ARQ schemes in resource-constrained wireless sensor networks: [Majority voting](https://en.wikipedia.org/wiki/Repetition_code) / [Repetition code1](http://www.inference.org.uk/mackay/itprnn/1997/l1/node6.html) = Spread Spectrum / [Repetition code2](https://www.cnblogs.com/henjay724/p/8457391.html)、post-detection、second generator polynomial、tradARQ/tradARQC、adaptive、coding gain/diversity gain
- Packet Combining in Sensor Networks: Cooperative diversity/Communication (Packet Merging)、HARQ、burst error、Linear block code、Corrrection capacity of Hamming code
    - Cooperative Communication in Wireless Networks: MIMO、Ad hoc、diversity、MIMO space-time codes、user-based
    - Cooperative Diversity in Wireless Networks: Efficient Protocols and Outage Behavior: MIMO、muti-path、fading channels、space diversity、relay channel、Repetition code、Hybrid ARQ
    - Improving Loss Resilience with Multi-Radio Diversity in Wireless Networks: block-based mergy/combining、false positive、increment crc、HARQ
### 4 信道建模
1. Gilbert-Elliot model (Burst error model)
2. - Frame erasure channel
   - Bit Binary symmetric channel (BSC)
3. Friis Free Space model
4. 评估时有: 
   - Coding gain
   - PDR
   - BER