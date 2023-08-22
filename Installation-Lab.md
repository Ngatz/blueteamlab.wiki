
I'm using ubuntu server version 22.04.3 for my virtual blue team lab. Ubuntu server iso can download on ubuntu website [Ubuntu-22.04.3 ISO](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso?_ga=2.239733574.476180944.1692669030-447777987.1692669030)

# A. Elasticsearch
You can refer [elasticsearch installation documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html), but in this documentation I will explain how i install elasticsearch in my Blue Team Lab.

## 1. Import Elasticsearch PGP Key
We need to import Elasticsearch PGP first before installation.
```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```

## 2. Install apt-transport-https Package
```bash
sudo apt-get install apt-transport-https
```

## 3. Save elastic repository in our server
I'm using elastic 8.x version
```bash
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```

## 4. Update and install Elasticsearch Debian Package
```bash
sudo apt-get update && sudo apt-get install elasticsearch
```

After you install Elasticsearch your terminal will show message of security auto configuration that contain elasticsearch password, you can save it first and can change the password later.

<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/0f0ba4c1-30bf-49bf-a6f0-4f1c18d2f135">
</p>

Change your IP if needed in elasticsearch configuration. Untagging  network.host and http.port and change the IP and Port
```bash
nano /etc/elasticsearch/elasticsearch.yml
```

<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/b8dccdda-2d9d-4472-88da-ce4df8861c00">
</p>

Elastic default configuration will use Server IP and port 9200. To run your elasticsearch automaticaly run when the server boot up you can run with systemd.

```bash
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
```

After that, you can run and stop your elasticsearch using systemd.

```bash
sudo systemctl start elasticsearch.service
sudo systemctl stop elasticsearch.service
```

You can check using your browser and go to url **https://YOUR_IP:ELASTICSEARCH_PORT**. If your installation sucessfull you can see the message like that.
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/1e90b02d-1b4c-4434-96ba-2a064a0b5c8f">
</p>

# B. Kibana
You can refer [kibana installation documentation](https://www.elastic.co/guide/en/kibana/current/install.html) to install kibana at your server, but in this documentation I will explain how i install kibana in my Blue Team Lab.

## 1. Install Kibana
You can install Kibana using this command

```bash
sudo apt-get install kibana
```

You need to change Kibana IP and Port if in Kibana configuration file. Untagging and change port and IP in server.port and server.host. I'm using IP 0.0.0.0 for Kibana so Kibana can access from Host.

```bash
nano /etc/kibana/kibana.yml
```
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/2a2aab41-f699-4dbf-87a1-a4ccb2b912bc">
</p>


## 2. Generate Enrollment Token Kibana
Before we run Kibana service, we need to generate enrollement token for Kibana using elasticsearch command

```bash
cd /usr/share/elasticsearch/bin
./elasticsearch-create-enrollment-token -s kibana
```

Copy your enrollment token kibana, token will be show in terminal after execute command
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/fbb3de61-a50c-4309-9a1c-370e8e41a8a7">
</p>

## 3. XPackSecurity Kibana
You need to input Kibana encryption key for XPack by using this command **(input 32 character)**

```bash
/usr/share/kibana/bin/kibana-keystore add xpack.encryptedSavedObjects.encryptionKey
```

insert **xpack.encryptedSavedObjects.encryptionKey : ${xpack.encryptedSavedObjects.encryptionKey}** into Kibana configuration file

<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/e13dbdeb-0a45-475b-88f0-1e94162f42cf">
</p>

## 4. Start Kibana Services

To run your Kibana automaticaly run when the server boot up you can run with systemd.
```bash
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
```

After that, you can start and stop your Kibana using this command
```bash
sudo systemctl start kibana.service
sudo systemctl stop kibana.service
```

If your Kibana sucessfuly running, you can access your Kibana dashboard by url **http://YOUR_IP:KIBANA_PORT**. Before your Kibana can access, you need to insert enrollment token Kibana that has been generated.
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/e82d97e3-aba8-4013-ba30-ac8a8e33a4ec">
</p>

After that, you need to insert verification code. You can know your verification code by using this command.
```bash
service kibana status
```

<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/64886748-4b4f-4b5c-a9e7-f852737d2f43">
</p>
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/a5688072-9043-4ba8-b923-ed75dabc6e63">
</p>


After insert verification code wait your Kibana completing setup

<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/24793ce2-ee60-429e-9039-cc51239ab548">
</p>
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/dff14cf0-6313-4ece-b4dd-44b573d14bcd">
</p>

# C. pfSense
pfSense is opensource firewall. We can use pfSense to mirroring our traffic to NIDS. We need to download pfSense Community ISO from [pfSense Website](https://www.pfsense.org/download/).
 
<p align="center">
<img width="500" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/9d7aa4b5-f1b1-4ca2-943e-99ba765bed61">
</p>

After your pfSense was downloaded, you can create new VM using pfSense ISO.
<p align="center">
<img width="395" alt="image" src="https://github.com/Ngatz/blueteamlab/assets/40788870/ae9c361f-ce53-4f1b-9a0e-1a218f98c9a2">
</p>


