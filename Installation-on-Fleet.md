# Kick off a cluster on AWS

[<img src="https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png">](https://console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#cstack=sn%7ECoreOS-alpha%7Cturl%7Ehttps://raw.githubusercontent.com/tleyden/open-ocr/master/docs/coreos-fleet/coreos-stable-pv.template)

* Go here: https://coreos.com/docs/running-coreos/cloud-providers/ec2/
* Launch a 3 node cloud formation
* At some point, it will ask you to inject an AWS key: use whatever you normally use to start EC2 instances.  For this discussion, let's assumed you used `aws`, which corresponds to a file you have on your laptop called `aws.cer`

# Setup SSH

In order to enable a coreOS node to communicate with another node over ssh (required for certain fleetctl commands like `status`), you will need to do a few steps to enable that.

**Add key to agent**

From the machine you are ssh'ing into the CoreOS cluster with (eg, your laptop), you need to add the injected AWS key to your ssh-agent.

```
$ ssh-add aws.cer
Identity added: aws.cer (aws.cer)
```

Now you are ready to ssh into your CoreOS cluster.

# SSH into CoreOS machine

* Go to EC2 console and pick any node, get the public IP
* ssh in using this command `$ ssh -i aws.cer -A core@<instance ip>`

# Configure security group

If you don't do this, the nodes won't be able to communicate over the required ports.  For example, nobody will be able to connect to the rabbitmq node.

* Go to AWS web console
* Select Security groups / CoreOS SecurityGroup
* Go to inbound section
* You should see two entries for ports 4001 and 7001, that use a custom ip of something like `sg-d06921ba`
* Create two more custom tcp rules for ports 5672 (rabbitmq) and 8080 (web server), and use the same custom ip as above rules use (`sg-d06921ba`).


# Start units

## rabbitmq

```
$ vi rabbitmq.service  # copy/paste the file contents from the gist below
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

## Start worker

```
$ vi worker.service  # copy/paste the file contents from the gist below, modifying rabbit ip address
$ fleetctl start worker.service
Unit worker.service loaded on 5b3c998b.../10.187.58.47
```

**Wait for it to start**

```
$ fleetctl list-units
```

You should see the `worker.service` as being active.

## Start httpd

```
$ vi httpd.service  # copy/paste the file contents from the gist below, modifying rabbit ip address
$ fleetctl start httpd.service
Unit httpd.service loaded on 5b3c998b.../10.187.58.47
```

**Wait for it to start**

```
$ fleetctl list-units
```

You should see the `httpd.service` as being active.

**Verify httpd**

*Note: you will need to replace `10.187.58.47` with the ip address shown when you started the unit.*

```
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract"}' http://10.187.58.47:8080/ocr
```

You should see a non-empty response that starts with "You can create local variables...", which is the result of the image being run through OCR.

# Exposing httpd port 8080 to outside world

I haven't tried this yet.

# Unit files gist

See [OpenOCR Fleet Unit Files](https://gist.github.com/tleyden/efc4912c5db193955a5f) gist.  [v2 in progress](https://gist.github.com/tleyden/f04528881dec4867a9e9)