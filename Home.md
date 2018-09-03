Documentation Set
========

Instructions
* [[PACKAGE USAGE Instructions]]

Protocols:
* [[Bootstrapping Protocol]]
* [[Service Discovery Protocol]]
* [[Access Control Protocol]]

Specification:
* [[Service discovery Metadata]]

Issues and Future Works
* [[Current Issues]]
* [[Identities Allocation and Application]]

Configuration
=======================

To configure a Bootstrapping Controller on RIOT OS, check [bootstrap/ndn-controller](https://github.com/Zhiyi-Zhang/ndn-riot-tests/tree/master/bootstrap/ndn-controller)

To configure a Access Controller on RIOT OS, check [access-control/controller-ace](https://github.com/Zhiyi-Zhang/ndn-riot-tests/tree/master/access-control/controller-ace)

To configure a normal node on RIOT OS, check [examples](https://github.com/Zhiyi-Zhang/ndn-riot-tests/tree/master/examples)

Functionalities
=======================
To understand each demo's functionality and how they work, check corresponding folder names in this repo

Notes
=======================

If using Access Control module in your application, make sure adding lines in your application makefiles
```
USEMODULE += cipher_modes
CFLAGS += -DCRYPTO_AES
CFLAGS += -DCRYPTO_THREEDES
```