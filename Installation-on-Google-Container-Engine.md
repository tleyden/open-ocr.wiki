
## Create a cluster

```
gcloud container clusters create open-ocr-kubernetes
```

## Install kubectl

```
gcloud components install kubectl
```

## Create RabbitMQ password

```
echo "rabbit-1f2d1e2e67df" > ./password
kubectl create secret generic rabbit-mq-password --from-file=./password

```

## Clone OpenOCR repo

```
git clone https://github.com/tleyden/open-ocr.git
```

## Launch RabbitMQ 

```
kubectl create -f kubernetes/pods/rabbitmq.yaml
kubectl create -f kubernetes/services/rabbitmq.yml
```

# Launch REST API Server

```
kubectl create -f kubernetes/pods/open_ocr_httpd.yml
kubectl create -f kubernetes/services/open_ocr_httpd.yml
```

# Launch OCR Worker

```
kubectl create -f kubernetes/replication-controllers/open-ocr-worker.yaml
```



# References

* https://cloud.google.com/container-engine/docs/quickstart




