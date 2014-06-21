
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

*Make sure that you substitute `DOCKER_HOST` with the host address from the above step, and choose a sensible value for `RABBITMQ_PASS`*

```
$ curl -O https://raw.githubusercontent.com/tleyden/open-ocr/master/launcher/launcher.sh
$ export DOCKER_HOST=107.170.72.189 RABBITMQ_PASS=supersecret2 HTTP_PORT=8080
$ chmod +x launcher.sh
$ ./launcher.sh orchard
```

## Verify that it's working 

From your workstation or any other machine, run:

```
$ export DOCKER_HOST=107.170.72.189 HTTP_PORT=8080
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract"}' http://${DOCKER_HOST}:${HTTP_PORT}/ocr
```

and you should see the following decoded OCR text output:

```
You can create local variables for the pipelines within the template by
preﬁxing the variable name with a “$" sign. Variable names have to be
composed of alphanumeric characters and the underscore. In the example
below I have used a few variations that work for variable names.
```
