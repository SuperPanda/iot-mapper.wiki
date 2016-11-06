# The types of MQTT Feeds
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
Apparently ClientId allows for broker to know which notifications need to be pushed on next reconnection (persistent sessions) (cleanSession=false on CONNECT)
# DynamoDB
TABLE -- NAME THE DEVICES -- CERTIFICATE MAPPING
TABLE -- CLIENT ID -- CERTIFICATE MAPPING
Use ClientID to find certificate, use certificate to retrieve the name.

Nice to have for extra features... but will hold out as long as possible.