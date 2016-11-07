# The types of MQTT Feeds
## Useful resources
### Design Considerations
```
Shadow: {

    Coordinates: {
        Lat: _____,
        Lng: _____
    },
    Payload: {
       SensorOrState1: ______,
       SensorOrState2: ______,
       SensorOrState3: _______
    },
    _Metadata: {
       SensorOrState1: {
          Label: "Temperature (K)",
          Description: "The internal operating temperature".
      },
      ...
    }
}
```
_Metadata is used so devices can be generic to the IoT platform, while allow a diverse range of uses.

When device first turns on, it should attempt to reload state $aws/things/.../get
When updating Coordinates outside of device, use $aws/things/MyThing-<ID>/update using desired property instead of reported. This will generate $aws/things/MyThing-<ID>/update/delta, which needs to be subscribed to by the device. Upon updating internal state, return the reported state.

### Another feature people may be interested in implementing is Last Will and Testimony
http://www.hivemq.com/blog/mqtt-essentials-part-9-last-will-and-testament
It allows people to know if there is ungraceful disconnection. This could be useful for disabling throttle of car attached to a raspberri pi on reconnect. Subscribe to the disconnect (what is it?)...
Car simulator...

### This section is basically a verbatim copy of the most useful content in following link
http://docs.aws.amazon.com/iot/latest/developerguide/thing-shadow-data-flow.html
1. Set shadow using: $aws/things/myLightbulb/shadow/update
```{
    "state": {
        "reported": {
            "color": "red",
            "number": 3
        }
    }
} ```
Subscribe to $aws/things/myLightBulb/shadow/update/accepted to validate
2. Request a device update shadow 
Send message to device to request change: $aws/things/myLightBulb/shadow/update
```{
    "state": {
        "desired": {
            "color": "green"
        }
    }
} ```
which will publish to  $aws/things/myLightBulb/shadow/update/delta
```
{
  "messageNumber": 1,
  "payload": {
    "version": 2,
    "timestamp": 1469564658,
    "state": {
      "color": "green"
    },
    "metadata": {
      "color": {
        "timestamp": 1469564658
      }
    }
  },
  "qos": 0,
  "timestamp": 1469564658309,
  "topic": "$aws/things/myLightBulb/shadow/update/delta"
}
```
The light bulb is subscribed to the $aws/things/myLightBulb/shadow/update/delta topic, so it receives the message, changes its color, and publishes its new state. To simulate this, use the AWS IoT MQTT client to publish the following message to the $aws/things/myLightbulb/shadow/update topic to update the shadow state:

{
    "state":{
        "reported":{
            "color":"green"
        },
        "desired":null}
    }
}
Use rules to republish topics from outside the AWS platform to AWS system topics
```
{
    "rule": {
    "ruleDisabled": false,
    "sql": "SELECT * FROM 'my/things/myLightBulb/update'",
    "description": "Turn my/things/ into $aws/things/",
    "actions": [{
        "republish": {
            "topic": "$$aws/things/myLightBulb/shadow/update",
            "roleArn": "arn:aws:iam::123456789012:role/aws_iot_republish"
        }
    }]
    }
}
```
For connection status, turn on Last Will and Testament; it will publish to the update:
{
    "reported":
    {
        "connected":"false"
    }
}
http://docs.aws.amazon.com/iot/latest/developerguide/using-thing-shadows.html#update-thing-shadow
## Existing MQTT Feeds by AWS
### Enrolment of Device Certificate
```$aws.../events/ something something /certificates/registered/... <CA certificate>```
Used by IoT Rules to...
.. there are ones related to device connect and disconnect
.. should find a webpage that lists them
## Device Information
-- ?get device to randomly generate ID then on connection map client ID to certificate ID

/devices/+s/metadata
/device/+s/attributes/payload -- replace
/device/+s/attributes/payload/<update one attribute> -- merge
/device/+/latlng

## The Shadow World

topic(2)
[1] http://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices

[2] http://stackoverflow.com/questions/27174271/what-is-the-clientid-needed-for
What is ClientId for? Apparently ClientId allows for broker to know which notifications need to be pushed on next reconnection (persistent sessions) (cleanSession=false on CONNECT)
https://aws.amazon.com/about-aws/whats-new/2013/09/05/announcing-amazon-dynamodb-geospatial-indexing/
# DynamoDB
TABLE -- NAME THE DEVICES -- CERTIFICATE MAPPING
TABLE -- CLIENT ID -- CERTIFICATE MAPPING
Use ClientID to find certificate, use certificate to retrieve the name.

Nice to have for extra features... but will hold out as long as possible.

```To delete the thing shadow, publish an empty message to the $aws/things/myLightBulb/shadow/delete topic. ```