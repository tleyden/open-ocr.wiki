**These instructions are in progress -- extracted from https://github.com/tleyden/open-ocr/issues/16**

# Kick off a cluster on AWS

* Go here: https://coreos.com/docs/running-coreos/cloud-providers/ec2/
* Launch a 3 node cloud formation
* Go to EC2 console and pick any node, get the public IP
* ssh in as `core@<instance ip>`

# Start units

## rabbitmq

```
$ vi rabbitmq.service  # copy/paste the file contents from below
$ fleetctl start rabbitmq.service
Unit rabbitmq.service loaded on 15d83e47.../10.150.82.60
```

**Wait for it to start**

It may show as "activating":

```
$ fleetctl list-units
UNIT			MACHINE				ACTIVE		SUB
rabbitmq.service	15d83e47.../10.150.82.60	activating	start-pre
```

After a while it will change to active.  Once it's active, you can move on to the next step.


## Start httpd

```
$ vi httpd.service  # copy/paste the file contents from below, modifying rabbit ip address
$ fleetctl start httpd.service
Unit httpd.service loaded on 5b3c998b.../10.187.58.47
```

**Wait for it to start**

```
$ fleetctl list-units
```

**It's not starting for me (goes to failed state), and when I try to check out the journal or the status, I get an error.  Reading http://cloudhelix.net/coreos-on-the-cloudhelix-platform/ to try to figure this out, but that's not working so far either.**

You should see the `httpd.service` as being active.

**Verify httpd**

```
$ curl -v http://10.187.58.47:8080/
```

# Unit files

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