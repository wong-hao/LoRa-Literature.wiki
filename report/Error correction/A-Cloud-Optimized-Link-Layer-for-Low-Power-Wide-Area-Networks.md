url_project: https://wise.ece.cmu.edu/projects/opr.html

url_video: https://www.youtube.com/watch?v=7Yv2q1auvK4

url_source: https://github.com/wong-hao/LoRa-Literature/blob/main/reported/Error%20correction/%E7%AC%AC%E5%9B%9B%E6%AC%A1%E6%B1%87%E6%8A%A5/A%20Cloud-Optimized%20Link%20Layer%20for%20Low-Power%20Wide-Area%20Networks.pdf

url_slides: https://github.com/wong-hao/LoRa-Literature/blob/main/reported/Error%20correction/%E7%AC%AC%E5%9B%9B%E6%AC%A1%E6%B1%87%E6%8A%A5/Presentation%20(chinese%20).pptx

### 1 问题

- [x] 删去一些不要的内容
- [x] 可以写稿子，但一定不能按稿念，会对不上
- [x] Frame Structure和7.2里的安全部分
- [ ] 通信过程:
  - mqtt是截获还是转发
  - mqtt是否能移植为socket通信过程
  - https://blog.nviso.eu/2020/07/06/introducing-ioxy-an-open-source-mqtt-intercepting-proxy/
  - https://iotbytes.wordpress.com/capturing-and-analysing-mqtt-packets/
- [ ] 如何获得原来的frame，比如获得哪些位置错了
- [x] CRC benchmark，获得了错误位后如何具体CRC过滤的
- [ ] 使用的什么CRC算法，网关纠错能否移植到中间服务器
- [x] 进行两网关实验，打印出两个crc对比
- [ ] 是PHYpayload吗，如果不是可以只看FRAMEpayload吗
- [x] [FEC与CRC的区别](https://bbs.csdn.net/topics/80119439)
- [ ] 怎么禁用FEC的
- [ ] BCL长什么样，其0-100体现在哪
- [x] 如何trace RSSI throughout the duration of a packet，是AN1200.21吗
- [x] 是对所有copy都纠错吗: 相关纠错论文说随机选一个或根据RSSI选一个最好的
- [x] LoRaServer[7]
- [x] focus on upstream packets
- [x] [no open sourced](https://github.com/OpenChirp/lorawan-service/issues/3#issuecomment-765803005)


### 2 源文件


#### 2.1 作者的主页 
[点击下载](http://artur.balanuta.com/)

#### 2.2 会议的详情 
[MobiSys 2020](https://www.sigmobile.org/mobisys/2020/)
