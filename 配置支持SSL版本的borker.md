### 常见问题
* 如果使用EC2的服务器,并且从外网访问broker,一定要注意修改 advertised.host.name 值,默认是InetAddress.getLocalHost.getHostAddress,在EC2上面获取的是内网IP. 
* 官方常见问题:https://cwiki.apache.org/confluence/display/KAFKA/FAQ

### 为什么需要支持SSL安全的broker
* 部署跨机房的kafka服务，需要把broker端口在公网开发
* 下面是一个脚本，用来生成密钥，他的密码是"test1234"，可以根据需要修改成你自己的
  * The definitions of the parameters are the following:
  * keystore: the location of the keystore
  * ca-cert: the certificate of the CA
  * ca-key: the private key of the CA
  * ca-password: the passphrase of the CA
  * cert-file: the exported, unsigned certificate of the server
  * cert-signed: the signed certificate of the server
```
#!/bin/bash
#Step 1
keytool -keystore server.keystore.jks -alias localhost -validity 365 -genkey
#Step 2
openssl req -new -x509 -keyout ca-key -out ca-cert -days 365
keytool -keystore server.truststore.jks -alias CARoot -import -file ca-cert
keytool -keystore client.truststore.jks -alias CARoot -import -file ca-cert
#Step 3
keytool -keystore server.keystore.jks -alias localhost -certreq -file cert-file
openssl x509 -req -CA ca-cert -CAkey ca-key -in cert-file -out cert-signed -days 365 -CAcreateserial -passin pass:test1234
keytool -keystore server.keystore.jks -alias CARoot -import -file ca-cert
keytool -keystore server.keystore.jks -alias localhost -import -file cert-signed
```


* 在kafka的server.properties需要增加以下配置，并重启服务

```
#listeners=PLAINTEXT://ip-172-31-24-88:9092
#用下面代码替换上面，无密码9092端口绑定到内网，SSL9093端口绑定到全部网卡(包括外网)。
listeners=PLAINTEXT://192.168.1.100:9092,SSL://:9093

# for ssl 
ssl.keystore.location=/opt/keys/server.keystore.jks
ssl.keystore.password=woaibeidanci
ssl.key.password=woaibeidanci
ssl.truststore.location=/opt/keys/server.truststore.jks
ssl.truststore.password=test1234
```

* 通过kafka自动命令，测试
```
#下面命令需要使用到客户端SSL配置client-ssl.properties
security.protocol=SSL
ssl.truststore.location=/opt/keys/client.truststore.jks
ssl.truststore.password=test1234

```
```
#命令行发送数据
./bin/kafka-console-producer.sh --broker-list localhost:9093 --topic test --producer.config config/client-ssl.properties

#命令行接收数据
./bin/kafka-console-consumer.sh --bootstrap-server localhost:9093 --topic test --new-consumer  --consumer.config config/client-ssl.properties
```

* 疑问
   * 如果客户端不配置client-ssl.properties，连接9093端口没有错误信息，服务器端日志也没记录。如果被恶意连接，应该会有风险
   * ssl.truststore.password 如果错误了，客户端会有报错信息，但是服务器没日志。
