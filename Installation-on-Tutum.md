**These instructions are under construction and don't work yet.  Check back later**

**These instructions are under construction and don't work yet.  Check back later**

### Current status

Fails with error:

```
[open-ocr-1] [Jun 13 23:45:10.237] 23:45:10.237667 [31mERROR: open /dev/urandom: no such file or directory[0m[2m -- open-ocr.(*OcrHttpHandler).ServeHTTP() at ocr_http_handler.go:42[0m
```

### Create an account on Tutum

This should be self-explanatory

### Launch RabbitMQ instance on CloudAMQP

*While it is possible to launch RabbitMQ on Tutum, it requires the use of [container links](http://docs.tutum.co/features/links/), so this tutorial uses [CloudAMQP](http://cloudamqp.com) instead*

* Create a new account on [CloudAMQP](http://cloudamqp.com)
* Launch a new AMQP instance
* From the [AMQP Console](https://api.cloudamqp.com/sso/cloudamqp/console) get your AMQP URL, eg, `amqp://<your_username>:<your_password>@tiger.cloudamqp.com/<your_username>`

## Launch OpenOCR HTTP API Server on Tutum

* Go to [Tutum.co](https://app.tutum.co) / Applications / Launch new application
* Choose **tleyden5iwx/open-ocr** for the image under public images
* Under Application Name, enter "open-ocr-httpd"
* Under Advanced Options / Ports, enter "8080/tcp" and hit Enter
* For Run Command, delete placeholder and enter 

```
open-ocr-httpd -http_port 8080 -amqp_uri amqp://<your_username>:<your_password>@tiger.cloudamqp.com/<your_username>
```

* Important note: in the step above you will need to **use your own RabbitMQ URI**.
* Launch the instance

## Launch OpenOCR Worker on Tutum

* Go to [Tutum.co](https://app.tutum.co) / Applications / Launch new application
* Choose **tleyden5iwx/open-ocr** for the image under public images
* Under Application Name, enter "open-ocr-worker"
* For Run Command, delete placeholder and enter:

```
open-ocr-worker -amqp_uri amqp://<your_username>:<your_password>@tiger.cloudamqp.com/<your_username>
```

* Important note: in the step above you will need to **use your own RabbitMQ URI**.
* Launch the instance

## Verify

### Find URL

* Find the Tutum application for the open-ocr-httpd application launched in the above step. 
* Click the container listed under the application.  
* Under endpoints, the far right column will contain a URL, eg `http://open-ocr-1-tleyden.delta.tutum.io:49600/`
* On your workstation, set an environment variable:

```
$ export OPEN_OCR_HOST=http://open-ocr-1-tleyden.delta.tutum.io:49600
```

### Curl Request

```
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract"}' ${OPEN_OCR_HOST}/ocr
```

and if it works, you should see response:

```
You can create local variables for the pipelines within the template by
preﬁxing the variable name with a “$" sign. Variable names have to be
composed of alphanumeric characters and the underscore. In the example
below I have used a few variations that work for variable names.
```