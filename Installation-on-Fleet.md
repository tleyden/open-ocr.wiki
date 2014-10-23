**These instructions are in progress -- extracted from https://github.com/tleyden/open-ocr/issues/16**

## httpd.service

```
[Unit]
Description=httpd
Requires=rabbitmq.service

[Service]
TimeoutStartSec=1
ExecStartPre=-/usr/bin/docker kill httpd
ExecStartPre=-/usr/bin/docker rm httpd
ExecStart=/usr/bin/docker run -p 8080:8080 --name httpd tleyden5iwx/open-ocr open-ocr-httpd -amqp_uri "amqp://admin:rabbit1@172.17.8.101" -http_port 8080
ExecStop=/usr/bin/docker stop httpd
```

## rabbitmq.service

```
[Unit]
Description=rabbitmq

[Service]
TimeoutStartSec=0
ExecStartPre=-/usr/bin/docker kill rabbitmq
ExecStartPre=-/usr/bin/docker rm rabbitmq
ExecStartPre=/usr/bin/docker pull tutum/rabbitmq
ExecStart=/usr/bin/docker run --name rabbitmq -p 5672:5672 -p 15672:15672 -e RABBITMQ_PASS=rabbit1 tutum/rabbitmq
ExecStop=/usr/bin/docker stop rabbitmq
```

## tesseract.service 

```
[Unit]
Description=tesseract

[Service]
TimeoutStartSec=30
ExecStartPre=-/usr/bin/docker kill tesseract
ExecStartPre=-/usr/bin/docker rm tesseract
ExecStart=/usr/bin/docker run --name tesseract tleyden5iwx/open-ocr open-ocr-worker -amqp_uri "amqp://admin:rabbit1@172.17.8.101"
ExecStop=/usr/bin/docker stop tesseract

[X-Fleet]
Conflicts=rabbitmq*
Conflicts=httpd*
```