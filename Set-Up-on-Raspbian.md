# Set Up on Raspberry Pies

We recommend to use Raspberry Pis as your hardware. Those are the target devices of this project, but we had some difficulties [setting them up](https://github.com/prezi/dashboard-controller/wiki/New-Raspberry-Pi). With this description we would like to help you avoid the pitfalls we have experienced.

You will need to build the binary from source on the Raspberry Pi or cross compile on another device. In this description we built the binaries on the Raspberry Pi. You only need to [build it on master instance](https://github.com/prezi/dashboard-controller/wiki/Master) as the [slaves can get the binary](https://github.com/prezi/dashboard-controller/wiki/Slave) from the master.