
I'm using ubuntu server version 22.04.3 for my virtual blue team lab. Ubuntu server iso can download on ubuntu website [Ubuntu-22.04.3 ISO](https://releases.ubuntu.com/22.04.3/ubuntu-22.04.3-live-server-amd64.iso?_ga=2.239733574.476180944.1692669030-447777987.1692669030)

# Elasticsearch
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

![image](https://github.com/Ngatz/blueteamlab/assets/40788870/0f0ba4c1-30bf-49bf-a6f0-4f1c18d2f135)

Change your IP if needed in elasticsearch configuration. Untagging  network.host and http.port and change the IP and Port
```bash
nano /etc/elasticsearch/elasticsearch.yml
```
![image](https://github.com/Ngatz/blueteamlab/assets/40788870/b8dccdda-2d9d-4472-88da-ce4df8861c00)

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

![image](https://github.com/Ngatz/blueteamlab/assets/40788870/1e90b02d-1b4c-4434-96ba-2a064a0b5c8f)

# Kibana
You can refer [kibana installation documentation](https://www.elastic.co/guide/en/kibana/current/install.html) to install kibana at your server, but in this documentation I will explain how i install kibana in my Blue Team Lab.

## 1. Install Kibana
You can install Kibana using this command
```bash
sudo apt-get install kibana
```


