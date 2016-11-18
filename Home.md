IMPORTANT: This device provisioning system requires support for TLSv1.2.
It costs $5 USD every million messages. 

# Design
## Goal
Build a framework to aid in experiments involving IoT devices. The project aims to simplify device provisioning to a single script, by deploying an cloud-ready IoT implementation, that can be used on microcontrollers and embedded computers that support X509 encryption. The devices will auto-register when connecting to the cloud allowing secure machine to machine (M2M) and remote administration. From the perspective of an admin, it is a matter of running the script and putting the files on the devices, and it should be cloud-ready. From the perspective of a user, just turning on the device automatically connect the device to the infrastructure.
### Framework for IoT maps that interact with devices
A map has been created that will use websockets to connect to the underlying model, allowing for manipulation of device states (ie. remote control).
### Secure in mind
The policies and rules are bootstrapped in the cloud when a device registers. This allows for the modification of permissions after the creation or registration of devices.
### Simplify Device Provisioning
#### Certificate Generator
##### Root CA Certificate Generator
##### Device Certificate Generator
#### Device Implementation
#### Device Provisioner
#### IoT Tracker Map Web Interface
### Ready to deploy code 
We have built a device that runs on linux and is ready to be copied onto a device and run.
It provides a User interface, follows design principles that make it easy to develop systems involving the web; from generating data structures to take advantage of the limited capacity of the system; such Cyclic rolling lists to support moving averages, with design notes on implementation and performance of different operations...
 to providing a schema to use for MQTT protocols that maintain capability information and metadata (such as the last timestamp
the design decouples sensing, actuation, communication, and UX in a way that allows the ability to switch out features. 


### Extendable
By providing utility scripts, documenting the design and providing links to material so others can learn how to modify relevant sections, will allow the IoT map framework to be extended by others to use other services. 
The CloudFormation template can be uploaded to AWS CloudFormation designer, and a GUI can be used to modify the framework and connect it to other services or even stacks. This allows the possibility of using the stack for machine learning and analytic tasks, controlling IoT devices as a swarm or visualisations of experiments involve positions. Further work would convert all the tasks to be managed by a nodeJS application; to provide better cross system support.
## Functional Requirements
### Just in time registration
The goal is to be able to automatically register a device when it presents a certificate that was signed by a trusted authority. This allows for devices to be provisioned offline, and will automatically register the device when it first attempts to connect. 
### Persistent registration
One of the benefits of using certificates in enrolment is that redeploying a stack, or creating a new stack, all the devices will be able to be registered (they can be de-registered, and policies and roles modified)
### Machine to machine communication
Machines need to be able to communicate with other machines
### IoT tracking
### Device and Data Agnostic IoT telemetry
It should not matter what data is being stored, so the telemetry messages need to embed the metadata. The devices can be real or simulated, as long as it is linked to a device certificate.
## Non-Functional Requirements
### Cost
The use of serverless technologies enables cost to be dependent on usage so that when experiments are not being conducted, costs are not being incurred.
### Flexible Use Case
## Other usages
Some alternative uses include using as an interface replaying IoT sensor data, mapping movement of traffic or vehicles, the intercepting of telemetry in industrial electronics and integrating all the data for digestion, remote control of devices.

## BIGGEST HELP
https://aws.amazon.com/blogs/iot/just-in-time-registration-of-device-certificates-on-aws-iot/

Todo: Add instructions for key steps in READMEs through the project and link to them
AWS IoT, DynamoDB, CloudWatch, Lambda, S3

https://console.aws.amazon.com/console/home?region=us-east-1
https://console.cloud.google.com

For those who want to deploy an hardware http://sudomakesense.blogspot.com.au/2015/10/docker-on-beaglebone-black.html

Using http://docs.aws.amazon.com/iot/latest/developerguide/protocols.html as a guide, I implemented the required authentication method as a service in AngularJS.


Followed http://www.ng-newsletter.com/posts/aws-js-sdk.html followed in attempt to merge the services of different cloud providers into a single page application. Involved exchanging  client IDs and API keys to establish 3rd party trust relationship.

http://docs.aws.amazon.com/AmazonS3/latest/dev/VirtualHosting.html
set s3 with url, name bucket after url; used cloudflare to manage dns to connect using Google+ API for cloud based identity management

Used the CloudFlare DNS service to setup a CNAME to refer to an S3 bucket which was hosting the Single Page Application (SPA). Something to note is that this is only possible if the bucket name matches the host name, for instance, I used a CNAME alias for iot.pandasportal.net to the S3 bucket, which was named iot.pandasportal.net.

# Next major steps
Set up Travis CI - commit to dev, it attempts to merge with staging where it runs all the tests (checks if all is good on the cloud), if pass then push to build, if fail then the revert commit on staging. I think that is the idea behind continuous integration
1. Remove dependence on S3 buckets for lambda and use versioning scripts to upload zips (despite only costing 1c so far)
2. Last Will Testament support for knowing when devices have been disconnected ungracefully and can store the location.
3. Add a DynamoDB (or another DB, I don't really like DynamoDB, probably because we haven't really spent much time together), that maps client Ids to thing names, so that when devices connect using the topic 'whoami', a lambda function can return the information to '/yourname/${clientId}'
4. Update permissions and refactor the Cloud Formation template so that policies, roles and other JSON files can be stored under there own folder, so that when they are changed, an automated build process would know which files need versioning, so that there aren't collisions
5. Build a system of topic rules that can emulate different networking protocols or ways of communication
## Future work
Creating authenticated API to allow for generating device certificates on the cloud.
Convert build utilities and scripts so that Continuous Integration can be used
-- this includes doing name switching when uploading new cloud formations / or preferrably using version systems
-- automatic versioning when build is successful
-- Mobile system
-- Properly developed JS library for building embedded devices that interface with this system
-- Exploring possibilities of creating collective intelligence systems simulations
-- Add ways to deploy certificates more easily on existing devices
--- use a phone app to scan a bar code when provision (the phone sends to cloud), when certificate is installed, so in the future, you scan the bar code and control the internals of the system, or automatically deploy changes to the code. I.e. when developing an IoT prototype, compilinng can be trigger by using a phone up to scan the bar code...
-- Creating a simulation framework
-- Be able to provide a design template of a system (like a processing plant with SCADA control systems), then easily create a User Interface to each of the control systems for reading and interacting with, by creating a software development kit that simplifies integration
-- much more

## Security Design Considerations
- All cloud services are provided a role which attached policies to restrict allowed actions to the absolute minimal.
- Devices are automattically registered, and have a policy attached to their device certificates, depending on the CA certificate that generated them. The policy, registration of devices in the IoT registry occur when attempting to connect for the first time; which uses an IoT rule to redirect the inbound connection attempt (which only works if device certificate is pre-approved in the form of a CA certificate being uploaded, and having auto-registration enbabled) to call  lambda function. The bootstrapping uses a hard coded name 'Trusted_Thing_Policy' to attach the policy to the device, generate the IoT Thing instance and name.
Currently known security issue or concerns
- The policy for trusted devices means that devices can affect modify other devices in the Amazon Cloud
- This is due to allowing all the permissions, in the trusted IOT policy, as a part of corner cutting to meet a deadline
-- Simple fix ARN + "/${iot:ClientId}" to resource field

Both geograpical and non-geographical tracking (Rectangle with arbitrary dimensions)
http://leafletjs.com/examples/crs-simple/crs-simple.html
http://angular-ui.github.io/ui-leaflet/examples/0000-viewer.html#/layers/wms-with-different-projection-example
Could even implement device controllers in the map overlay
Could control SCADA system with GUI
Supports heatmaps
## Simple to deploy
- non-functional
- explain why CloudFormation is good for this
- devices can be setup in bulk offline
- Using own CA certificate to generate device certificate
-- This allows for Just-in-time registration and bootstrapping
-- The device can talk to the IoT platform because trust has already been established
-- When devices connect for the first time, they are given an identity (for IoT shadow) and policies on what actions are permissible are attached
-- Extensible - scripts and helpers have been developed to aid in the AWS development process, to automatic packaging of scripts, device simulation tools (create and remove devices) to aid in bootstrap development - lots of tools.
## Proof of implementation
We have created a nodeJS device, which simulates sensor data and movement; with the ability to switch between ```ROAM_AND_SENSE```, ```ROAM_ONLY```, ```SENSE_ONLY```, ```IDLE``` (hopefully) from the map page. We used the aws-iot-sdk nodejs library, as it can be used on smaller devices, like beagle bone or Raspberri PIs, so the code can easily be port by copying and pasting the folder. The map in the following simulation screenshot has a red X near the ivory coast, marking the position it is currently at. This is used to cross reference with the IoT tracking map.
![Screenshot of device simulator](https://github.com/SuperPanda/iot-mapper/blob/master/diagrams/device-simulator.png?raw=true)
## Payload Schema Design
We generate a schema that embeds metadata in the JSON, so a wide range of data can be server the IoT platform. An example of the meta data schema that allows us to store operating states which can be used to generate UI controls:
```
{
  "Coordinates": {
    "Lat": 1.0,
    "Lng": 2.0
   },
  "Payload": {
    "Status": "ROAM_AND_SENSE",
    "Temperature": 31,
    "Humidity": 0.56
  },
  "_Metadata": {
    "Status": {
      "Label": "Status of the device",
      "Description": "The state of the device",
      "DataType": "Enum",
      "Timestamp": 100
    },
    "Temperature": {
      "Label": "Temperature in Celsius (C)",
      "Description": "The internal operating temperature",
      "DataType": "Decimal",
      "Timestamp": 110
    },
    "Humidity": {
      "Label": "Humidity (%)",
      "Description": "The level of humidity",
      "DataType": "Decimal",
      "Timestamp": 123
    },
    "_Enum": {
      "Status": [
        "ROAM_ONLY", "SENSE_ONLY", "ROAM_AND_SENSE", "IDLE"
      ]
    }
  }
}

```
## Serverless
- functional?
- to meet this: If not in use, then there is no cost (double check) *NON-FUNCTIONAL REQUIREMENT*
- IoT rules
-- Record data to database
-- Call Lambda functions to deal with registration
- more...
## Extensionable / Modular
- Made possible in CloudFormation
## Low Cost
## Ability to track location of devices, ability to access the last available data point, record of data changes over time, ability for Just-in-time registration / zero-conf setup (Functional)
# CloudFormation Schematics 
## As of version 4... (continuous integration with version control not yet implemented)
![](https://github.com/SuperPanda/iot-mapper/blob/master/diagrams/cloudformation-diagram-v4.png?raw=true)
# Use Cases
- Tracking Items
- Analytics/Simulation

# Guides
## Installation
Need AWS account
Need to create an IAM user with the appropriate role, just select administrator role.
Now install AWS CLI
Following the AWS CLI installation guied, use your IAM user's Access Id and Secret Access Code when configure AWS CLI; ensure to set us-east-1 as the region.
Now we need to upload the lambda functions to an S3 bucket. Scripts have been provided that create the zip files for each lambda function and uploads to S3. Provided scripts list your buckets and allow you to select, or if a argument is passed to the script, it will change the bucket. The scripts for Lambda function maintainence use the last bucket by default. See the Lambda Function README for more information.
Upload CloudFormation template in AWS management console and set the Lambda functions bucket parameter to the one that was set earlier.
Now generate the CA certificate as per the CA certificate README, and upload the CA certificate (by clicking on CA certificate, not certificate in the IoT dashboard).
Now the front end needs to be uploaded. At the moment you need a Google Maps API key, so run the ```insert-google-api-key.sh <GOOGLE_MAPS_API_KEY>``` Alternatively, just edit the index.html file and replace the place holder between pointed brackets in the URL for the maps javascript file.
If you want to run the device simulator, generate the keys in the certificate generator (device provisioner is used instead when creating other devices).
To provision devices, use the generate device offline script. This will create a folder with the provided name of the device, containing a keystore folder with all the certificates and keys needed to connect to the AWS IoT.
## READMEs
- [CloudFormation README](http://) - Broken link, create file... Add instructions on how to upload, dependencies, how to access edit and how to deal with problems of resources needing different names (and how utility scripts have been provided throughout the project the reduce complications)
- [The CA certificate generator README](https://github.com/SuperPanda/iot-mapper/blob/master/certificate-generator/CA-generation/README.md) - Used to generate the certificate that will sign all others
- [Device certificate generator README](https://github.com/SuperPanda/iot-mapper/blob/master/certificate-generator/device-certificate-generation/README.md) - The guide to generating the device certificates, though it might be easier to use the device provisioner instead.
- [Device provisioner README](https://github.com/SuperPanda/iot-mapper/tree/master/device-provisioner/README.md)
- [Lambda functions README](https://github.com/SuperPanda/iot-mapper/tree/master/lambda-functions/README.md)
- [Map Front-end README](https://github.com/SuperPanda/iot-mapper/blob/master/iot-map-frontend/README.md)

# Tutorials
## AWS CloudFormation Master Class
[![AWS CloudFormation Master Class](https://img.youtube.com/vi/6R44BADNJA8/0.jpg)](https://www.youtube.com/watch?v=6R44BADNJA8)
This tutorial was very useful to understand the different elements of CloudFormation; from being able to pass parameters, to using JSON-styled functions.

## AWS re:Invent 2015 - Amazon DynamoDB Deep Dive 
[![AWS re:Invent 2015 - Amazon DynamoDB Deep Dive](https://img.youtube.com/vi/ggDIat_FZtA/0.jpg)](https://www.youtube.com/watch?v=ggDIat_FZtA)

## Rameez Loladia, 3 August 2016, Just-in-Time Registration of Device Certificates on AWS IoT
https://aws.amazon.com/blogs/iot/just-in-time-registration-of-device-certificates-on-aws-iot/
It should be noted that while this tutorial was followed closely to implement Just-in-time registration, a great deal of effort was made to implement the tutorial as a CloudFormation template (the tutorial assumes use of AWS console and cli, which were not used). Furthermore, instead of adding inline policies in the lambda function, CloudFormation policies are attached to certificates. While following the guide, more time was spent in the CloudFormation developer documentation.

# Manuals and Resources
http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html

## AWS IoT
[IoT Developer Guide](http://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html).

IoT SQL is performed on MQTT topics, see [IoT SQL Developer Guide](http://docs.aws.amazon.com/iot/latest/developerguide/iot-sql-reference.html).

[MQTT data flows for IoT Shadow](http://docs.aws.amazon.com/iot/latest/developerguide/thing-shadow-data-flow.html) details how to publish and subscribe with MQTT to interact with the IoT Shadow.

[IoT Shadow Topics](http://docs.aws.amazon.com/iot/latest/developerguide/using-thing-shadows.html) details how to use IoT shadow and instructions to trim message payload.



## CloudFormation
When editing the CloudFormation template, whether in the CloudFormation designer view in the management console or via a text editor, check [AWS CloudFormation's Template Reference Guide](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)

# Acknowledgements
Derived code from:
> Add content from source code here...
Make sure when you zip the lambda functions, you zip the files not the folder
- name the file index.js, make sure to create a bucket in us-east-1
# This was a very useful guide to just in time registration
This project has attempted to automate the tasks involved in JIT registration; and have attempted to turn the described infrastructure into a redeployable CloudFormation template.
https://aws.amazon.com/blogs/iot/just-in-time-registration-of-device-certificates-on-aws-iot/
https://aws.amazon.com/blogs/aws/new-just-in-time-certificate-registration-for-aws-iot/

## Idea to have an IoT Catalog
https://aws.amazon.com/blogs/compute/implementing-a-serverless-aws-iot-backend-with-aws-lambda-and-amazon-dynamodb/
![](https://awscomputeblogimages.s3-us-west-2.amazonaws.com/IoTBackend_Picture1.png)

## Not sure, I was using serverless to begin with I need to double check what i used
https://serverlesscode.com/post/cloudformation-deploy-lambda-resources/

-Use cloud front as CDN for AngularJS page- Used S3 bucket...

# Setup... How to deploy
Create an Amazon AWS account
Create IAM user
Add Access keys
IAM add permissions
"The AWS Access Key needs a subscription"

## What do you need?
Install AWS CLI
Install NodeJS
jq and openssl
Cygwin?, Mac or Linux shell to run helper scripts

# Troubleshooting
"The AWS Access Key needs a subscription" - contact support.
... something about index not working with lambda in CloudWatch logs ... make sure to zip the contents of the function, and not the folder...

# Acknowledgements
https://github.com/allenhwkim/angularjs-google-maps


# Resources (move to wiki and review how much was used)

[0] https://blog.yadutaf.fr/2012/10/07/common-dynamodb-questionsmisconceptionsrecipes/
Some DynamoDB recipes

[1] https://serverless.zone/iot-with-the-serverless-framework-e228fae87be
If I am to use MQTT, we need to use X.509 certificates. The device gateway requires use of TLS 1.2.
- IoT rule actions are used to invoke Lambda or DynamoDB. Uses DeviceId and timestamp as keys for the table.
- Did not end up using serverless
?[2] http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-iam-user.html
AWS::IAM::User is used to create a new user.

[3] https://serverless.zone/an-abstracted-serverless-microservices-architecture-33706fabc516#.v4emm2npr
Abstracted serverless microservice architecture. Serverless service is deployed using CloudFormation and creates APIs have a unique endpoint.

[4] http://docs.aws.amazon.com/iot/latest/developerguide/iot-rule-actions.html
AWS IoT Result Actions - what to do when an IoT rule is triggered

## Code snippets used from:
https://gist.github.com/johncmckim/5d149fb2416f38957c2d0e30f56c6aba


