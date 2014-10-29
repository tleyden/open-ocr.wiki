# Kick off a cluster on AWS

[<img src="https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png">](https://console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#cstack=sn%7ECoreOS-alpha%7Cturl%7Ehttp://tleyden-misc.s3.amazonaws.com/open-ocr/coreos-stable-pv.template)

Parameters:

* 3 nodes (default)
* Discovery URL - as it says, you need to grab a new token from https://discovery.etcd.io/new and paste it in the box.
* KeyPair:  use whatever you normally use to start EC2 instances.  For this discussion, let's assumed you used `aws`, which corresponds to a file you have on your laptop called `aws.cer`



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

```
$ wget https://raw.githubusercontent.com/tleyden/open-ocr/master/docs/coreos-fleet/start-fleet.sh
$ chmod +x start-fleet.sh
$ ./start-fleet.sh
```

# Wait for units to start

`fleetctl list-units` should show all units as active / running:

```
$ fleetctl list-units
UNIT				MACHINE				ACTIVE	SUB
httpd.service			7a3deefa.../10.13.190.245	active	running
rabbitmq.service		87ce46ea.../10.169.56.130	active	running
rabbitmq_announce.service	87ce46ea.../10.169.56.130	active	running
worker.service			d2a28265.../10.63.23.86		active	running
```

# Verify 

Get the IP address of the httpd.service, in this case `10.13.190.245`, and then try to call the OpenOCR REST API to decode an image.

```
$ curl -X POST -H "Content-Type: application/json" -d '{"img_url":"http://bit.ly/ocrimage","engine":"tesseract"}' http://10.13.190.245:8080/ocr
```

You should see "You can create local variables .. " which is the decoded OCR output.

# Debugging

If things aren't working, you'll first need to make a change to the SSH setup before you can debug it.

## Enable SSH between CoreOS nodes 

In order to enable a coreOS node to communicate with another node over ssh (required for certain fleetctl commands like `status`), you will need to do a few steps to enable that.

**Add key to agent**

From the machine you are ssh'ing into the CoreOS cluster with (eg, your laptop), you need to add the injected AWS key to your ssh-agent.

```
$ ssh-add aws.cer
Identity added: aws.cer (aws.cer)
```

## Viewing logs

If the httpd.service unit did not start, you can view the logs by running:

```
$ fleetctl journal httpd.service
```

## SSH in

To ssh into the httpd.service unit, run

```
$ fleetctl ssh httpd.service
```

# Exposing httpd port 8080 to outside world

I haven't tried this yet.

