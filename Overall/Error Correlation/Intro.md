### 1 LoRa物理层 / pre-detection、pre-decoder
#### 1.1 涉及到
1. collision
2. parallel
3. LoRa的物理层结构、调制解调(FIT)

#### 1.2 论文
1. Charm: Exploiting Geographical Diversity Through Coherent Combining in Low-Power Wide-Area Networks
2. Empowering Low-Power Wide Area Networks in Urban Settings
3. NetScatter Enabling Large-Scale Backscatter Networks
4. FTrack: Parallel Decoding for LoRa Transmissions
5. Do LoRa Low-Power Wide-Area Networks Scale?: Path loss
6. Chime Frequency Configuration for Low-Power Wide-Area Networks in a Heartbeat
7. SCLoRa: Leveraging Multi-Dimensionality in Decoding Collided LoRa Transmissions
8. mLoRa: A Multi-Packet Reception Protocol in LoRa networks
### 2 无线通信物理层 / pre-detection、post-decoder
1. PPR Partial Packet Recovery for Wireless Networks: 
   - partial
   - soft decision
   - HARQ
   - hamming distance
2. MRC 
### 3 无线通信应用层 /post-detection、post-decoder
#### 3.1 纠错码 (Forward Error Correction) 
1. Dare: 
   Fountain code
   path model
   ARQ
   Erasure channel
2. Code Combining-A Maximum-Likelihood Decoding: 
   ARQ
   soft decision (weighted packet)
   max-likelihood
   BSC
3. Beyond the Bits Cooperative Packet Recovery Using Physical Layer Information:
   - spatial diversity
4. Embracing Corruption Burstiness: Fast Error Recovery for ZigBee under Wi-Fi Interference: 
   - burst errpr
   - partial retransimission
5. From Rateless to Distanceless: Enabling Sparse Sensor Network Deployment in Large Areas: 
   - Sparse
   - muti-path effect
   - Rateless code
6. Channel Coding for Better QoS in LoRa Networks: 
   - PDR
   - ARQ
7. Fragmentation and Forward Error Correction for LoRaWAN small MTU networks: 
   - inter-packet FEC
8. Augmenting LoRaWAN Performance With Listen Before Talk
#### 3.2 检错码: 

---
- ARQ (虽然有可能没有用到检错码，但是后面方法的起源)
1. An Adaptive ARQ Scheme with Packet Combining for Time Varying Channels: 
   - number of transmissions
   - coding complexity at the transmitter
   - decoding complexity at the receiver
   - hard decision decoder
   - adaptive scheme
   - transmission efficiency
   - throughput
2.  Retransmission Error Control with Memory: 
       - ARQ (LoRaWAN: Type I HARQ)
       - FEC
       - modulo-2 sum
       - bit-error overlay
       - pattern of error
       - burst channel
3.  AUTOMATIC-REPEAT-REQUEST ERROR-CONTROL SCHEMES: 
       - error control
       - ARQ
       - FEC
       - hybrid ARQ
       - linear perfect codes (hamming code)
       - buffer
4.  An ARQ Scheme with Packet Combining: 
       - type-I hybrid ARQ
       - type-II hybrid ARQ
       - double errors
       - BER
       - PER
       - FCS
       - probability
5.  Selection Diversity Based ARQ Schemes and Their Enhancements Using Packet Combining in a Slow Rayleigh Fading Channel: 
       - time diversity
       - space diversity
       - Antenna diversity
       - hard decision
       - post
6.  Adaptive rate error control through the use of diversity combining and majority-logic decoding in a hybrid-ARQ protocol: 
       - diversity combining
       - majority-logic decoding
       - coding gain
       - type-I hybrid-ARQ
       - hard decision
       - buffer

---

- 传统方法
1. A cloud-optimized link layer for low-power wide-area networks
2. Combining for cooperative WLANs – A reality check based on prototype measurements:  
   - spatial diversity
   - relay、Channel
   - State Information (CSI)
   - post-decoder
1. A Practical Implementation of an Improved Packet Combining Scheme for Wireless Sensor Networks: 
   - Cooperative communication
   - MIMO
   - transmission power
   - sensitivity
2. Practical packet combining for use with cooperative and non-cooperative ARQ schemes in resource-constrained wireless sensor networks: 
   - [Majority voting](https://en.wikipedia.org/wiki/Repetition_code) / [Repetition code1](http://www.inference.org.uk/mackay/itprnn/1997/l1/node6.html) = Spread Spectrum / [Repetition code2](https://www.cnblogs.com/henjay724/p/8457391.html)
   - post-detection
   - second generator polynomial
   - tradARQ/tradARQC、adaptive
   - coding gain/diversity gain
   - Channel State Information (CSI)
3. Packet Combining in Sensor Networks: 
   - Cooperative diversity/Communication (Packet Merging)
   - HARQ
   - burst error
   - Linear block code
   - Corrrection capacity of Hamming code
4. Cooperative Communication in Wireless Networks: 
   - MIMO
   - Ad hoc
   - diversity
   - MIMO space-time codes
   - user-based
5. Cooperative Diversity in Wireless Networks: Efficient Protocols and Outage Behavior: 
   - MIMO
   - muti-path
   - fading channels
   - space diversity
   - relay channel
   - Repetition code
   - Hybrid ARQ
6. Improving Loss Resilience with Multi-Radio Diversity in Wireless Networks: 
   - block-based mergy/combining
   - false positive
   - increment crc
   - HARQ

- 新方法
1.  Aggressive Packet Combining for Error Control in Wireless Networks: 
       - retransmission
       - bit-by-bit majority voting
       - error control
       - buffer
       - bit pattern
       - probability
       - Hybrid ARQ
2.  Adaptive Packet Combining Scheme in Three State Channel Model: 
       - ARQ
       - retransmission
       - NAK
       - double error
       - buffer
3.  ARQ and Packet Combining with Post-reception Selection Diversity: 
       - post-reception
       - double error
       - triple error
       - probability
       - 3-branch diversity system
4.  Modified Packet Combining using Error Forecasting Decoding To Control Error: 
       - BEC
       - bit wise
       - double error
       - probability
       - pair-wise
5.  A Combined Technique of SC + MPC + APC to Achieve Higher Error Correction Probability and Throughput Over APC
and MPC Techniques in a Wireless Network:
    - three branches diversity system (multi-path)
    - pair-wise
    - backward error Correction
    - buffer
    - half-corrected
    - post-reception
    - hidden error
    - double error
    - probability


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
4. Jamming of LoRa PHY and Countermeasure