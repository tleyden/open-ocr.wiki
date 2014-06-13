

## Install Orchard CLI tool

See the [Orchard Getting Started Guide](https://www.orchardup.com/docs)
for instructions on signing up and installing their CLI management tool.

## Find out your host address

```
$ orchard hosts
NAME                SIZE                IP
default             512M                107.170.72.189
```

The ip address `107.170.72.189` will be used as the `DOCKER_HOST` env variable below.

## Launch docker images

```
$ curl -O https://raw.githubusercontent.com/tleyden/open-ocr/master/launcher/launcher-orchard.sh
$ export DOCKER_HOST=107.170.72.189 RABBITMQ_PASS=supersecret2 HTTP_PORT=8080
$ chmod +x launcher-orchard.sh
$ ./launcher-orchard.sh
```

## Continue steps in README

See the [README](https://github.com/tleyden/open-ocr/blob/master/README.md#test-the-rest-api) for instructions to [Test the REST API](https://github.com/tleyden/open-ocr/blob/master/README.md#test-the-rest-api)