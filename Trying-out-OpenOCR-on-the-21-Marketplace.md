
A demo service of OpenOCR is running on the 21 marketplace!  

To try it, [download the 21 client](https://21.co/signup/) and run:

```
21 buy -X POST -H "Content-Type: application/json" \
-d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract"}' \ 
http://10.244.164.194:8000/ocr
```

Happy OCR'ing!