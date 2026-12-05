NOTE: "git checkout main" then "git pull --prune" then "git branch -d feature-brains" commands succesively jumped the AI authorship to 44% (To be checked in the report!)

# Insider Trading App (CLI)

An app that helps you find a company's financial info + their insider trading transaction (Finnhub) and combines it with data from prediction markets (Polymarket)

Live site: https://shyaka.tech
Quick Video Walkthrough: https://youtu.be/Q-bKHp5cEhk

## APIs Used
[Finnhub](https://finnhub.io/docs/api): Company's profile, insider traditing transactions, it requires a key which you must add in your .env file if you are going to run this locally!

[Polymarket](https://docs.polymarket.com/api-reference/events/list-events): Used to get active events and their details, doesn't require a key.

## Running locally
You must have python installed, ttyd and a Finnhub API key

```bash
git clone clone https://github.com/shyakanga/Playing-Around-with-APIs.git
cd Playing-Around-with-APIs
python3 -m venv .venv && source .venv/bin/activate
pip install requests python-dotenv
python main.py
```

## Deplyement strategy

```
Load Balancer (HAProxy, round robin and ssl) to HTTP:80 -> Nginx on web-01 and web-02 to ttyd:7681 -> python main.py
```

[ttyd](https://github.com/tsl0922/ttyd) is a tool that helps display the terminal in the browser. I configured it to accept one visitor and end the instance once they leave. Since Nginx is the one that is being listened to by the load balancer, it proxies to ttyd.


## Configuration 

**Note**: Most of the work was done while doing intranet projects, it were things like setting up both web servers, giving them custom headers, adding A records for their repective subdomains (including the load balancer in this case). For the load balancer it was: getting a certificate for https and configuring its ssl termination, and setting up the round robin for splitting the requests to both webservers!

Web 01: http://web-01.shyaka.tech
Web 02: http://web-02.shyaka.tech
Lb 01: http://lb-01.shyaka.tech and https://www.shyaka.tech and https://shyaka.tech

**One both web servers**

```bash
sudo git clone https://github.com/shyakanga/Playing-Around-with-APIs.git /apps/web-infra-summ-apis
cd /apps/web-infra-summ-apis
sudo apt install -y python3-venv
sudo pyhton3 -m venv .venv
sudo .venv/bin/pip install requests python-dotenv
sudo useradd --system --no-create-hom --shell /usr/sbin/nologin insider
sudo chown root:insider .env 
sudo chmod 640 .env


sudo -u insider sh -c 'nohup /usr/local/bin/ttyd -i lo -p 7681 -W -O -m 10 .venv/bin/python main.py >'
```

**Nginx Configuration** (`/etc/nginx/sites-available/default`)

```nginx

location / {
    proxy_pass http://127.0.0.1:7681;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}

```

```bash
sudo nginx -t
sudo service nginx reload
```

**On the Load Balancer**

```haproxy

frontend http_in
    bind *80:
    redirect scheme https code 301

frontend https_in
    bin *:443 ssl crt /etc/haproxy/certs/shyaka.tech.pem
    default_backend http_out
    option forwardfor

backend http_out
    balance rounrobin
    server web01 [my sensitive web01 ip address] check
    server web02 [my sensitive web02 ip address] check

```

```bash

sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo service haproxy relaod

```