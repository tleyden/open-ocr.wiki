
[Description of Stroke Width Transform](http://answers.opencv.org/question/18101/java-opencv-tesseract-ocr-code-regocnition/?answer=35462#post-id-35462)

### Running it

```
$ export AMQP_URI=amqp://admin:${RABBITMQ_PASS}@${DOCKER_HOST}/
$ docker run -d tleyden5iwx/open-ocr-preprocessor open-ocr-preprocessor -amqp_uri "${AMQP_URI}" -preprocessor "stroke-width-transform"
```

### Verifying it

```
curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract", "preprocessors":["stroke-width-transform"]}' http://${DOCKER_HOST}:${HTTP_PORT}/ocr
```

Expected result:

```
You can create local variables for the pipelines within the template by
preﬁxing the variable name with a “55” sign. Va 'able names have to be
composed of alphanume 'c characters and e underscore. In the example
below I have used a few variations that wor for variable names.
```