# ZAB协议状态机
## DISCOVERY
当ZK集群Leader被选出，开始LEADER确认（调用方法Leader.leader()方法，ZAB状态进入DISCOVERY。

## SYNCHRONIZATION
当Leader确认完成，Leader的epoch确认完成，ZAB协议状态进入SYNCHORIZATION；

## BROADCASTING
当Leader的zxid和leader地址确认完成，ZAB协议进入BORADCASTING，然后启动zkServer；

特别地，Leader确认分为了两个阶段，SYNC和BORAD；前者完成epoch的确认，后者完成server地址和zxid确认。个人认为，目的是防止在确认阶段，避免出现epoch倒退现象，并基于倒退的epoch产生新的leader。
