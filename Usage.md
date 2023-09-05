# 概要

作者：武汉大学 廖杨旭
Github地址：[liaosunny123 (EpicMo) (github.com)](https://github.com/liaosunny123)

# 设计方案
## 前置

### 使用库

- picocli：提供Cli框架，提供Command Params Parser等功能
- lombok：提供 getter 自动生成的功能
- okhttp：提供调用Master WebAPI
- gson：提供Json反序列化支持
- commons-text：提供字符串处理
- tubemq-client：提供Producer和Consumer功能

### 构建流程

已在提交 Commit 中提交了 Pom.xml，通过对于平台的识别自动生成 tubectl 运行脚本，方便 Jar 程序运行。
同时，采用 Fat Jar 构建，打包了依赖库。

**请构建时跳过单元测试**

## 设计细节

以 picocli 框架为主体，采用分层结构：`Main-Controller-SubCommand` 的模式。
输入的命令会是如下样子：
`tubectl [Main参数] [Controller] [Controller参数] [SubCommand] [SubCommand参数]`
- Main：提供ctl运行时基本参数的设定，支持Debug日志输出和Interactive交互模式（适用于长对话）
- Controller：目前下分Consumer，Producer，Topic和Help控制器，负责转发对应的消息和提供Controller的参数，例如在Topic需要提供Master地址，Key等要素。并且得益于这种设计，用户可以保留Master，Key等信息，在交互模式下不用重复输入。
- SubCommand：执行对应的指令，并且可以通过Option模式提供对应的参数，参数又分两种：
	- 显式命名参数：通过显式Option提供参数值，添加到请求的Query中
	- 隐式命名参数：通过Map以Key-Value形式提供参数对，添加到请求的Query中

得益于项目的这种设计，Cli具有高度的横向扩展性，添加新的SubCommand和Controller及其方便。

# 使用

## 完善的帮助模式

1. 编译项目，使用 `maven clean package`，Build Success后可以在 target 文件夹看到输出文件和 tubectl.cmd / tubectl.sh 的脚本
2. 运行脚本（以下我们使用 tubectl.cmd 脚本）

```bash
.\tubectl.cmd help
```

我们可以得到输出提示：

```bash
Missing required parameters: '<cmdType>', '<action>'
Usage: tubectl help <cmdType> <action>
provide help information
      <cmdType>   cmdType: help, topic, consume, produce.
      <action>    action name, with the parent command if not provided.
```

根据提示，我们输入对应的信息，例如：

```bash
.\tubectl.cmd help topic
```

我们可以得到输出提示：

```bash
Usage: topic [-k[=<key>]] [-c=<hostAddr>] [COMMAND]
provide topic related action
  -c, --connect=<hostAddr>   connect targeted host, with 127.0.0.1:8080 default
  -k, --key[=<key>]
Commands:
  list    list topic information
  modify  modify existed topic
  delete  delete target topic, softly default
  add     add new topic
```

这便是 tubectl 的自带帮助，我们可以输出更详细的帮助：

```bash
.\tubectl.cmd help topic list
```

```bash
Usage: list [-djlp] [-b=<brokerId>] [--create-user=<createUser>]
            [--modify-user=<modifyUser>] [-t=<topicName>] [-m=<params>]...
list topic information
  -b, --broker-id=<brokerId>
                       limit target broker id
      --create-user=<createUser>
                       limit topic create user
  -d, --detail         show detailed details in list format
  -j, --json           print all information in json format
  -l, --list           show mini details in list format
  -m, --map=<params>   provide map params, in Key=Value model
      --modify-user=<modifyUser>
                       limit topic modify user
  -p, --pretty         make json format pretty if printing in json format
  -t, --topic-name=<topicName>
                       limit target topic name
```

帮助命令的模式是：提供 Controller 选项，对于 SubCommand 需要自己提供，如果不存在会输出 Controller 帮助。Controller帮助会携带有 SubCommand 的列表。

## 多种交互模式

上面我们看到的是 **单行交互** ，ctl 还具有 **多行交互** 模式。输入 -i 进入：

```bash
PS H:\Data\Project\Inlong\Source\inlong\inlong-tubemq\tubemq-cli\target> .\tubectl.cmd -i
Entering interactive mode, will auto ignore first passed action, please enter now. Use `quit` or `exit` to quit tubectl interactive mode

TubeCtl UNCONNECTED >
```

这样我们可以连续输入命令。

**并且我们输入命令中如果提供了Addr，Key等信息，这些信息会自动保存，无需第二次提供**。

## 使用

**注意：Cli目前只是一个Demo版本，由一些参数未能实现，如果本版本Cli有幸Merged，笔者会第一时间补全相关功能和Doc，本Cli只是一个最小示例**

**注意：Cli目前虽然只是一个最小示例，但是本文档也没有完全把功能讲述完（因为比较冗长）。本文档旨在提供一个最小的使用环境，阐述操作。**
### 进入

由于本文章为最小示例，需要连续使用命令，因此我们进入交互模式：

```bash
.\tubectl.cmd -i
```

```bash
Entering interactive mode, will auto ignore first passed action, please enter now. Use `quit` or `exit` to quit tubectl interactive mode

TubeCtl >
```

### 话题相关

#### 查询

**注意，本MD可能会出现Header换行的情况，这是因为MD自带的代码块宽度较小导致的，在实际情况下不会出现这个问题**

我们进行话题查询：

```bash
TubeCtl > topic -c 127.0.0.1:8080 -k abc list
```

```bash
Count: 1
Topic Name:  __offset_history__
topicInfo:
            Name  BrokerId      createUser      createDate   acceptPublish acceptSubscribe
offset_history__         1      systemSelf  20230815130754            true            true
```

**注：当使用一个命令时，这个Address和Key会自动保存，因此我们下面的输入不需要提供 Address 和 Key 了**

我们可以使用其他方式输出：

**Json**：

```bash
TubeCtl > topic list -j
{"result":true,"errCode":0,"errMsg":"OK","data":[{"topicName":"__offset_history__","maxMsgSizeInMB":1,"topicInfo":[{"topicName":"__offset_history__","brokerId":1,"topicNameId":-2,"brokerIp":"127.0.0.1","brokerPort":8123,"topicStatusId":0,"numTopicStores":1,"numPartitions":10,"unflushThreshold":1000,"unflushInterval":10000,"unflushDataHold":0,"memCacheMsgSizeInMB":3,"memCacheMsgCntInK":10,"memCacheFlushIntvl":20000,"acceptPublish":true,"acceptSubscribe":true,"deletePolicy":"delete,168h","dataStoreType":-2,"dataPath":"","dataVersionId":0,"serialId":1692104874018,"createUser":"systemSelf","createDate":"20230815130754","modifyUser":"systemSelf","modifyDate":"20230815130754","runInfo":{"acceptPublish":"true","acceptSubscribe":"true","numPartitions":"10","numTopicStores":"1","brokerManageStatus":"online"}}],"infoCount":1,"totalCfgNumPart":10,"isSrvAcceptPublish":true,"isSrvAcceptSubscribe":true,"totalRunNumPartCount":10,"authData":{}}],"count":1}
```

**Json Pretty**：

```bash
TubeCtl > topic list -jp
{
  "result": true,
  "errCode": 0,
  "errMsg": "OK",
  "data": [
    {
      "topicName": "__offset_history__",
      "maxMsgSizeInMB": 1,
      "topicInfo": [
        {
          "topicName": "__offset_history__",
          "brokerId": 1,
          "topicNameId": -2,
          "brokerIp": "127.0.0.1",
          "brokerPort": 8123,
          "topicStatusId": 0,
          "numTopicStores": 1,
          "numPartitions": 10,
          "unflushThreshold": 1000,
          "unflushInterval": 10000,
          "unflushDataHold": 0,
          "memCacheMsgSizeInMB": 3,
          "memCacheMsgCntInK": 10,
          "memCacheFlushIntvl": 20000,
          "acceptPublish": true,
          "acceptSubscribe": true,
          "deletePolicy": "delete,168h",
          "dataStoreType": -2,
          "dataPath": "",
          "dataVersionId": 0,
          "serialId": 1692104874018,
          "createUser": "systemSelf",
          "createDate": "20230815130754",
          "modifyUser": "systemSelf",
          "modifyDate": "20230815130754",
          "runInfo": {
            "acceptPublish": "true",
            "acceptSubscribe": "true",
            "numPartitions": "10",
            "numTopicStores": "1",
            "brokerManageStatus": "online"
          }
        }
      ],
      "infoCount": 1,
      "totalCfgNumPart": 10,
      "isSrvAcceptPublish": true,
      "isSrvAcceptSubscribe": true,
      "totalRunNumPartCount": 10,
      "authData": {}
    }
  ],
  "count": 1
}
```

**List**：

```bash
TubeCtl > topic list -l
Count: 1
Topic Name:  __offset_history__
      Info:  __offset_history__
```

**详细List**：

```bash
TubeCtl > topic list -ld
Count: 1
Topic Name:  __offset_history__
      Info:  __offset_history__
        Child Name: __offset_history__
        Broker Id: 1
        Broker Ip: 127.0.0.1
        Broker Port: 8123
        Delete Policy: delete,168h
        Create User: systemSelf
        Create Date: 20230815130754
        Accept Publish: true
        Accept Subscribe: true
        Broker Manage Status: online
```

#### 添加

向 BrokerId 为 1 添加 test 话题：

```
TubeCtl > topic add 1 test
Add topic success!

Added topic name "test" in brokerId: 1
```

此时，我们可以看到：

```
TubeCtl > topic list -l
Count: 2
Topic Name:  test
      Info:  test

Topic Name:  __offset_history__
      Info:  __offset_history__

```

#### 修改

将 test 话题修改为不可订阅(s, subscribe)：

```
TubeCtl > topic modify 1 test -s false
Modified topic success!

Modified topic name "test" in brokerId: 1
```

**注意，本文不会提供完整的用法，如果需要使用请使用 help 自行查阅：** 

```
TubeCtl > help topic list
Usage: list [-djlp] [-b=<brokerId>] [--create-user=<createUser>]
            [--modify-user=<modifyUser>] [-t=<topicName>] [-m=<params>]...
list topic information
  -b, --broker-id=<brokerId>
                       limit target broker id
      --create-user=<createUser>
                       limit topic create user
  -d, --detail         show detailed details in list format
  -j, --json           print all information in json format
  -l, --list           show mini details in list format
  -m, --map=<params>   provide map params, in Key=Value model
      --modify-user=<modifyUser>
                       limit topic modify user
  -p, --pretty         make json format pretty if printing in json format
  -t, --topic-name=<topicName>
                       limit target topic name
```

#### 删除

删除 test ：

```
TubeCtl > topic delete 1 test
Can not fetch result from TubeMQ Server with error: 0 , OK
Child error:
BrokerId: 1 happens error: The values of acceptPublish and acceptSubscribe must be false before change status of brokerId-topicName(1:test) record!
```

我们发现了错误，这个错误是预期现象（Broker要求）：

我们可以通过几种方式完成这个操作：

1. 按照要求，同时关闭它的发布状态

```
TubeCtl > topic modify 1 test -p false
Modified topic success!

Modified topic name "test" in brokerId: 1
```

此时删除成功：

```
TubeCtl > topic delete 1 test
Remove topic success! with soft mode.

Remove topic name "test" in brokerId: 1
```

2. **CLI自实现** 强制删除，通过追加参数 -f 来强制删除

```
TubeCtl > topic delete 1 test -f
Remove topic success! with soft mode.(Forced)

Remove topic name "test" in brokerId: 1
```

**注意：** 为了安全，Cli 并不会以 Hard 模式强制删除，以避免出现**生产事故**。

### 消费和生产相关

#### 生产

**发布**：

```
TubeCtl > produce -c 127.0.0.1:8715 publish test
Using master address: 127.0.0.1:8715
Published the topic!
```

首先，我们使用 `-c` 连接到 Master，使用 publish 指令发布一个 test 话题。

**注意：这个 Master 地址会自动保存，并且可以和consume公用，也就是下文不需要再次指定 Master 地址**

**发送消息**：

```
TubeCtl > produce send test "this is a test message"
Send message success!
```

**发送消息也可以追加 Header，Attribute，在此并不做阐述**
#### 消费

消费一个消息：

```
TubeCtl > consume -g topicGroup test
Connected successfully! Waiting for message...
Received message:
    Topic Name:test
    Topic Index:3254747567459663872
    Message Data: 116 104 105 115 32 105 115 32 97 32 116 101 115 116 32 109 101 115 115 97 103 101
```

**注意：TopicGroup信息也被自动保存，如果需要修改下次显式提供即可，否则一直使用保存的topic**

由于消费了一次消息，因此我们需要再次发送一个消息：

```
TubeCtl > produce publish test "this is a test message"
Published the topic!
```

发送消息后，我们又可以接受新的消息了：

```
TubeCtl > consume test -sk
Connected successfully! Waiting for message...
Received message:
    Topic Name:test
    Topic Index:4403778108352626688
    Message Data: 116 104 105 115 32 105 115 32 97 32 116 101 115 116 32 109 101 115 115 97 103 101
```

**注意：** 这个地方我们追加了一些参数：

- -s：表示我们**不消费**这个消息，这样我们就不用再次发布消息。
- -k：表示我们**维持**同一个consume，并且自动保存我们的Topic信息

**在默认情况下，我们每次consume会创建一个新的consume对象**。

这样的话，我们连续输入：

```
TubeCtl > consume -sk
```

可以一直快速得到相同的输出！这是因为我们维持了状态，也节省了创建开销。

**注：** 一定要记得我们维持了状态，所以我们如果再次输入：

```
TubeCtl > consume test -sk
```

会出错，这是因为我们 **已经** 订阅了 test 话题。

**注：** 每次均需要显式提供 -sk 参数，以表示我们继续维持。

除了上述直接得到消息外，我们也可以以其他方式打印输出文本，例如我们发送消息时使用的是字符串，那么我们以字符串模式输出：

使用 `-f [type]` 来定义输出的格式

```
TubeCtl > consume -sk -f string
Using last register topic...
Connected successfully! Waiting for message...
Received message:
    Topic Name:test
    Topic Index:4925223512773230592
    Message String: this is a test message
```

**注**：我们也可以显式更多的信息，提供Attribute，在此也不再阐述