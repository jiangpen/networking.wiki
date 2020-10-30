remote accessing an IoT device is very useful for debugging purpose.

However, the IoT device may not have public IP address. What is more, the PC you want to access the IoT device also does not have public IP address. So it is a private to private networking connection.

Here is how to use revert SSH to access a IoT device from home PC.

As both PC and IoT device don't have public address, the first thing is to have a bridge server which has public address. So if you are using AWS IoT, a AWS EC2 instance can use for this purpose.

Steps:
1) Start an AWS EC2 instance(or any Linux server with public IP) , for example has public IP :200.200.200.200.
2) From IoT device, initial a SSH connection with revert option to this EC2 instance. If you use AWS IoT, it can be done by a IoT jobs.
```
ssh -R  200000:localhost:22 yourusername@200.200.200.200
```
Now a tunnel is established with port forwarding the 20000 to IoT device port 22 (SSH port).
3) From you PC, SSH to this AWS EC2 instance, generate key pairs, and Upload your SSH public key to the 'Security credentials' .
```
ssh yourusername@200.200.200.200
```
4) initial connection to IoT device. As tunnel has been built, you EC2 instance port 20000 will revert map to IoT device port 22.
```
ssh root@localhost -p 20000
```