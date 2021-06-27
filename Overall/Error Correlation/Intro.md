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