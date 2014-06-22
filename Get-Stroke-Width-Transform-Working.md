[Description of Stroke Width Transform](http://answers.opencv.org/question/18101/java-opencv-tesseract-ocr-code-regocnition/?answer=35462#post-id-35462)

### Running it

```
$ export AMQP_URI=amqp://admin:${RABBITMQ_PASS}@${DOCKER_HOST}/
$ docker run -d tleyden5iwx/open-ocr-preprocessor open-ocr-preprocessor -amqp_uri "${AMQP_URI}" -preprocessor "stroke-width-transform"
```

### Verifying it

```
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage-swt","engine":"tesseract", "preprocessors":["stroke-width-transform"]}' http://${DOCKER_HOST}:${HTTP_PORT}/ocr
```

Expected result:

```
YH XMCDMTDC
```

### Compare to non stroke-width-transform version

```
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage-swt","engine":"tesseract"}' http://${DOCKER_HOST}:${HTTP_PORT}/ocr
```

Expected result:

```
E' ,‘YHwacpMTDCH ;
 3?". ‘  V‘L"~m> I shah-r}. I’VMU' i 5: 1“”. A"
```
