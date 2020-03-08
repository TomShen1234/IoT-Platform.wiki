Welcome to the IoT-Platform wiki!

This page shows the basics of the API needed to operate this software. 

## Client:

`run.py`:

The client's run script needs to receive parameters in a json format into the `command` get parameter: 

`device`: The control that needs to be set.

Additional parameters depends on the type of control. 

**Switch**:

`state`: The new state of the switch (0 or 1). 

---

`status.py`:

This script does not take any parameter and returns status of all devices. 

---

## Server

`execute.py`:

The execute script takes 2 parameters in HTTP GET form-encoded format:

`device`: the device to forward the request to (don't add .local)

`command`: the command to forward to the client (see above)

---

`getstatus.py`:

The get status script takes 1 parameter in HTTP GET form-encoded format:

`device`: the device to forward the request to (don't add .local)

It will retrieve status of all controls within the device. 