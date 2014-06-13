**These instructions are under construction and don't work yet.  Check back later**

**These instructions are under construction and don't work yet.  Check back later**

### Create an account on Tutum

This should be self-explanatory

### Launch RabbitMQ instance

* Go to Applications / Launch new application
* Choose **tutum/rabbitmq** for the image under public images
* On Application Configuration, use defaults
* Under Environment Variables, add RABBITMQ_PASS=supersecret2 (replacing supersecret2 with your password of choice)

## Launch OpenOCR HTTP API Server

* Go to Applications / Launch new application
* Choose **tleyden5iwx/open-ocr** for the image under public images
* Under Advanced Options / Ports, enter "8080/tcp" and hit Enter
* For Run Command, enter `open-ocr-httpd -amqp_uri "${AMQP_URI}" -http_port ${HTTP_PORT}`  <-- What should the AMQP_URI be?

## Launch OpenOCR Worker

* Go to Applications / Launch new application
* Choose **tleyden5iwx/open-ocr** for the image under public images
* For Run Command, enter `open-ocr-worker -amqp_uri "${AMQP_URI}"`  <-- What should the AMQP_URI be?
