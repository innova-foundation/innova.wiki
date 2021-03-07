# CollateralNode Setup Guide

### Self-Send Transaction

**Step 1** 
Click on Receive Coins tab in top toolbar and select the button in the bottom left hand corner named _New Address_. Type the Label for address (Example - CN1) and click ok.

**Step 2** 
Right Click new address entry in the Address List (Will pop up after you click ok) and click _Copy Address_. From there head to the Send Coins tab in the top toolbar and paste in the _Pay To_ section (The Label should auto-fill with the label name you entered when creating the address). In the _Amount_ section type 25000 then click the _Send_ button in the bottom right corner. Confirm Send & Confirm Transaction Fee.

**Step 3**
Wait 500 Confirmations (During the wait you can configure the VPS server)

### VPS Configuration

Log into VPS (Can be acquired from a service like Vultr, OVH, or DigitalOcean) via Putty connection or ssh

Update Linux 

```sudo apt-get update && apt-get upgrade -y```

Install Dependencies

```sudo apt-get --assume-yes install git unzip build-essential libssl-dev libdb++-dev libboost-all-dev libqrencode-dev libminiupnpc-dev libevent-dev obfs4proxy```

```sudo apt-get install libevent-dev && sudo apt-get install obfs4proxy```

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

```ufw allow 14530/tcp```

```ufw logging on```

```ufw --force enable```

Compile Daemon 

```git clone https://github.com/innova-foundation/innova```

```cd innova```

```git checkout master```

```cd src```

```sudo make -f makefile.unix```

```strip innovad```

```sudo cp ~/innova/src/innovad /usr/local/bin/innovad```

```./innovad -daemon```

```./innovad stop``` or ```killall innovad```

Then you need to modify the innova.conf file in the .innova folder

```nano /root/.innova/innova.conf```

Then change port from 14530 to-> 14539

Set ```collateralnode=0``` to 1 (true)

Set ```collateranodeaddr=VPSIP:14539``` (Copy the IP address of the VPS you are logged into and save this IP address somewhere)

Set ```collateralnodeprivkey=``` with the genkey. To get this load up your local Qt GUI wallet that you performed the self send on and click the _Debug Window_ button in the Lower left section of the toolbar. From there type ```collateralnode genkey``` and use that in the VPS conf. Please save it as well in the same place you saved the VPS IP address information.

After press Ctrl + X then Y then press Enter

After run the daemon to sync with the network

```innovad -daemon```

### Local Wallet Configuration

**Step 1** 
Load the Qt Wallet and bring up the debug console once more. Type ```collateralnode outputs``` to get the Tx Hash and Output Index on the self send(Example: "5af1128578d8d501b09ba03a93b99bb9929bad1fa5bf7a4a84332ba3ed83c802" <--Tx Hash : "0" <-- Output Index). Save this information in the same place you saved the VPS IP address & your _collateranode genkey_. 

**Step 2**
Click on the Collateral Nodes tab in the top toolbar and select _My Innova Collateral Nodes_ list. You should then see the _Create_ button on the upper right hand corner above the Collateral address section. Click this

**Step 3**
A window will popup after clicking the _Create_ button, from here you must fill out the information with the data we saved along the way

```Alias - Address Label for Selfsend - Example: CN1```

```Address - VPSIP:14539```

```Privkey - collateralnode genkey```

```TxHash - Transaction Hash from collateralnode outputs```

```Output Index - Output Index from collateralnode outputs```

**Make sure there are NO SPACES before or after any of the entered information**

_To Edit collateralnode.conf information head to AppData/Roaming folder and enter the Innova folder_

**Step 4 - This step is uneeded but can be done as wallet has default cnconflock=1** 
Edit the innova.conf file for your Qt Wallet (Tools -> Open Wallet Configuration File. Or head to AppData/Roaming/Innova Folder to edit)

Add ```cnconflock=1``` to conf file (under ```staking=1```)

Save Changes

**Step 5**
Restart Qt Wallet

### Starting Collateral Node

**Step 1**
Open _Debug Console_ and type ```collateralnode start-alias FS1``` 

(Alternatively you can just press the _Start_ or _Start All_ button in the Collateral Nodes -> My Innova Collateral Nodes)

**Step 2**
Head to configured VPS and type ```./innovad collateralnode start```

To get information on Collateral Node from vps type ```./innovad collateralnode status``` 

```./innovad masternode status``` also still works

**In the My Innova Collateral Nodes tab in your QT wallet used for the self-send, the QT will show Registered once you start your COllateralNode and then Verified, Online, and finally Active. Wait 1 complete round for rewards. 1 round is roughly how many CollateralNodes are up, and that's how many blocks a round will last.**