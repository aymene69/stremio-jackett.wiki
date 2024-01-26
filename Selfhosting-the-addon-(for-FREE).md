During this guide, I will show you how to selfhost the addon FOR FREE!

(If you already have a VPS, go to step 16)

## Guide
We will be using Oracle Cloud for that. They provide a free VPS lifetime (https://www.oracle.com/cloud/free/)
1) Go to https://www.oracle.com/cloud/free/ and select "Start for free"
2) Register normally, enter your credit card at the end, and remember your login details
3) Login here https://www.oracle.com/cloud/sign-in.html and go to Instances 

![](https://i.imgur.com/rcflj8m.png)

4) Click on create instance

![](https://i.imgur.com/433Nfal.png)

5) Choose a name for your instance

![](https://i.imgur.com/MPxqh8X.png)

6) In Image and shape, in Image select "Ubuntu" and "Canonical Ubuntu 22.04" image.
7) In Shape, select Ampere and VM.Standard.A1.Flex, then put 4 OCPUS and 24 amount of memory

![](https://i.imgur.com/NUNCVwj.png)

8) In Add a SSH Key, click on Save private key
9) In Boot volume, uncheck Use in-transit encryption and check Specify a custom boot volume size. Then, replace boot volume size from 50 by 200 and replace VPU from 10 to 20
9) Click on create and let the instance creation process finish
10) Click on your instance, and once it is running, under Primary VNIC, select the subnet (should be subnet-xxxxxx)
11) Under security list, select the Default security list
12) Click add Ingress Rules and fill everything like in the picture below

![](https://i.imgur.com/CacobcE.png)

13) Click "Add ingress rules" and go back to the instance page (the one you came on in step 10)
14) Under Primary VNIC, save somewhere the Public IPV4 address, you will need it later.

15)
- For Windows
  - Download MobaXterm https://mobaxterm.mobatek.net/download-home-edition.html
  - Go to session, select SSH. In remote host, put the IP you saved just before, and check username and write "ubuntu". Click on advanced settings, check "use private key" and select the file you downloaded ending with ".key"
  - Hit OK, and you're connected to your free VPS!


- For macOS
  - Open Terminal, and go to the directory where you downloaded the file ending with ".key" (typically `cd Downloads`)
  - Type `chmod 400 yourfile.key`. Don't forget to replace yourfile.key with the name of the file you downloaded.
  - Then type `ssh -i yourfile.key ubuntu@vps_ip`. Don't forget to replace yourfile.key with the name of the file you downloaded and vps_ip with the IP you saved just before. You're connected to your VPS!


16) Copy and paste the following command:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/aymene69/stremio-jackett/main/install.sh)"
```

17) It will update and install packages necessary for installing the addon and Jackett.

18) At one moment, it will prompt for your email. Enter your email, press enter
19) Then it will prompt for your domain. Before entering anything, please go to https://www.noip.com/sign-up and sign-up. Once logged in, go to https://my.noip.com/dynamic-dns and create a Hostname. In My host, put something unique. In IPv4 Address, enter the IP of your VPS (the one you saved before)
20) Click enter and copy the generated hostname (should look like "yourchoice.ddns.net")
21) Back in the terminal, enter the generated hostname and hit enter.
22) At the end you should see a link for the addon and a link for Jackett.
23) Go to Jackett, configure an indexer, then copy the API key on top of the page.
24) Go to the addon, configure it, add the Jackett link, and the Jackett API key.

TADA !
