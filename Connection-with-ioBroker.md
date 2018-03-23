# ioBroker & homeemqtt
To use hommeetomqtt with ioBroker you need to do a few things.


## Starting in ioBroker
First of all you need to install the MQTT Adapter within ioBroker. Click Adapters and search for the MQTT Broker/Client Adapter.

![Adapter Install](https://github.com/bjwelker/homeeToMqtt/blob/master/images/iobroker_mqtt_adapter.png)

Here click the **+** sign and the Adapter will be installed to ioBroker. After that the preference pane will be open and you have to set a few things.

![Adapter Settings Tab 1](https://github.com/bjwelker/homeeToMqtt/blob/master/images/mqtt_settings_1.png)

![Adapter Settings Tab 2](https://github.com/bjwelker/homeeToMqtt/blob/master/images/mqtt_settings_2.png)

Fire up the adapter under instances by clicking the red arrow behind the mqtt.x instance you just installed.

Now you are ready for step **2!**

## Setting up homeetomqtt
SSH into the system you want to run homeetomqtt and jump to the folder where you want to download to. Now start downloading homeetomqtt by typing `> git clone https://github.com/odig/homeeToMqtt.git` after the git clone is done jump to the homeetomqtt folder `> cd homeetomqtt` and install the nodeJS modules homeetomqtt needs to run `> npm i`

Now you got everything beside the config so lets create one! `> touch config.json` and edit it `> nano config.json`

## The config.json
Since we want human readable objects in ioBroker we need the following config settings to run.

```
{
  "homeeUserName": "mqtt",
  "homeePassword": "mqtt",
  "homeeServer": "homee.box.ip",
  "mqttServer": "iobroker.ip",
  "mqttUserName": "",
  "mqttPassword": "",
  "publish": false,
  "publishHuman": true,
  "publishInt": false,
  "publishBool": false,
  "subscribe": false,
  "subscribeHuman": true,
  "identifier": "devices/status/",
  "identifierHuman": "status/",
  "identifierInt": "devices/int/",
  "identifierBool": "devices/bool/",
  "homeeStatusRepeat": true,
  "statusTimer": 180,
}
```

Save the config.json and you're ready to go.
Test your setup by typing `> node app.js` and take a look at the ioBroker objects under your mqtt instance.

If everything runs fine you can setup homeetomqtt running as a service or just by forver it´s up to you.