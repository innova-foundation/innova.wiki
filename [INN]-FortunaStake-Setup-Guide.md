# FortunaStake Setup Guide

### Self-Send

This self-send requires 101 confirms before being able to start. Send exactly 25000 INN to an address and give that address a label Example - FS01.

Script for VPS Portion Located Here
This will pull master branch and compile the latest wallet. And add a cronjob to restart wallet every hour to make sure things stay in sync.

https://github.com/-TBA

QT Wallet
After sending 25000 INN to a labelled address, we need the following; transaction hash and index of the 25000 send, fortunastake private key, and your VPS IP address.

```FS01 VPSIPADDRESS:14539 FORTUNASTAKEPRIVKEY TRANSACTIONHASH INDEXNUMBER```

Sample **fortunastake.conf**

```FS01 11.11.12.13:14539 6J8tAUsVhXBgfdeewqsdghySWEQEeb4XGSC251sM7bYQgEXh7 f08d926f92cc4c65321344828f6394f41121903502459ffde4ef7aef39e6392b 0```

fortunastake private key

```fortunastake genkey```

fortunastake transaction hash and id

```fortunastake outputs```

Get the VPS of your ip and use this

After creating your fortunastake.conf, save and restart the QT wallet.

Sample QT **innova.conf** ( add this to QT .conf )

```fsconflock=1```

```staking=1```

Now that address has locked the 25000 INN collateral.

### VPS
Get a VPS from somewhere like Vultr, make note of its IP address for the above fortunastake.conf creation for the QT wallet. On the VPS

Update Linux

```sudo apt-get update && apt-get upgrade -y```

Install Dependencies
 
```sudo apt-get install -y git unzip build-essential libssl-dev libdb++-dev libboost-all-dev libqrencode-dev libminiupnpc-dev libgmp-dev libevent-dev autogen automake  libtool```

Install Fail2Ban

```sudo apt install fail2ban```

Create **Swap File**

```sudo fallocate -l 2G /swapfile```

```sudo chmod 600 /swapfile```

```sudo mkswap /swapfile```

```sudo swapon /swapfile```

```echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab```


Install **Firewall**

```sudo apt install ufw -y```

```ufw default allow outgoing```

```ufw default deny incoming```

```ufw allow ssh/tcp```

```ufw limit ssh/tcp```

```ufw allow 14531/tcp```

```ufw allow 14539/tcp```

```ufw logging on```

```ufw --force enable```


Compile and Install Wallet (most likely need to add swapfile below). If using 18.04 use this link instead of the instructions below ->

```git clone https://github.com/innova-foundation/innova```

```cd innova```

```git checkout master```

```cd src```

```make -f makefile.unix```

```strip innovad```

```sudo mv ~/innova/src/innovad /usr/local/bin/innovad```
 
Create innova.conf in the **.innova** folder. Notice the . in the folder name.

**innova.conf**

```rpcuser=USEARANDOMNAME```

```rpcpassword=USEARANDOMPASSWORD```

```daemon=1```

```port=14539```

```fortunastakeprivkey=6J8tAUsVhXBgfdeewqsdghySWEQEeb4XGSC251sM7bYQgEXh7```


run innovad by typing

```innovad```

**Start**

Go back to your QT, go to debug console and type.

```fortunastake start-alias FS01```

In the My Innova Fortuna Stakes tab in your QT collateral wallet, the QT will show Registered once you start your FortunaStake and then Verified, then Online, then Active. Wait 1 complete round for rewards. 1 round is roughly how many FortunaStakes are up, and that's how many blocks a round will last.

**Status Check**

masternode status still works for specific reasons, but use fortunastake status for easy to read information

```fortunastake status```



--------------Credits to BuzzkillB for original Guide I used as a base--------------