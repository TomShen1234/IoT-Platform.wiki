With the availability of the automated script, manual installation should only be done in situations where the automatic installer doesn't work. The step is quite similar to what the automated script do. 

## Setting up clients

For this step you have to use a Raspberry Pi (it cannot be the same one as your server). Make sure the Raspberry Pi is connected to the internet. 

Currently there is one supported class: Simple Switch. 

It allows you to toggle a light, a fan, etc. on and off. 

You can setup multiple switches on a single Raspberry Pi. 

First, install the same set of software you installed for the server. Here's the command once again:

`sudo apt-get install python3 python3-pycurl python3-zeroconf apache2`

Then, download and unzip the client files just like the server files, and place them into the web server's folder:

```
curl -SL https://github.com/TomShen1234/IoT-Platform/releases/download/1.0/client-v1.zip | tar -xf - -C .
sudo cp client/* /var/www/html
```

Now configure the client's web server to accept Python scripts just like how you did with the server. 

## Configure local discovery service

In order for the server to discover your Raspberry Pi client, you need to configure a "Bonjour" service. To do that, create a new file called `iot.service` at `/etc/avahi/services/` and paste in the following contents:

```
<?xml version="1.0" standalone='no'?><!--*-nxml-*-->
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
<name replace-wildcards="yes">%h</name>
<service>
<type>_iotdevice._tcp</type>
<port>80</port>
</service>
</service-group>
```


## Writing configuration file

Create a new file in `/var/www/html` called `config.json`. edit it. 

Paste the following into the file:
```
[
    {
        "displayName":"<name of control>",
	    "parameterName":"state",
        "type":"switch",
        "className":"simpleswitch",
        "gpio":<port number here>
    }
]
```

Replace `<port number here>` with the port number you plugged in your switch into. Replace `<name of control>` with the display name of the switch (displayed in the app). 

To get help with the GPIO port number on the Raspberry Pi, see http://pinout.xyz. 

For multiple switches on one devices, follow this pattern:

```
[
    {
        "displayName":"<name of control 1>",
        "parameterName":"state",
        "type":"switch",
        "className":"simpleswitch",
        "gpio":<port number here>
    },
    {
        "displayName":"<name of control 2>",
        "parameterName":"state2",
        "type":"switch",
        "className":"simpleswitch",
        "gpio":<port number here>
    }
]
```

**IMPORTANT**: Make sure the `parameterName` (aka `state` and `state2`) do not repeat, that's the unique identifier for each switch!

For even more devices, just follow the pattern (note the comma at the end of the first closing bracket, that's important). 

Finally allow the webserver to access the physical GPIO pins: `sudo adduser www-data gpio`. 