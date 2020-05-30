The DingZ Plugin offers a number of settings that can be used to tailor it to your specific setting. This includes 

* [Motion-sensor polling](Motion-sensor)
* Auto-discovery
* Callback port and hostname override

The following paragraphs give more detail on each setting.

[[images/Dingz-Plugin-Settings.png|DingZ Plugin Settings]]

## Motion-sensor polling
Allows you to switch between *polling* the motion sensor from the DingZ or telling the DingZ to *push* the status of the motion sensor to your Homebridge. Both modes have their advantages and disadvantages, depending on your needs and expectations you might want to chose either one. Default is *poll*. See the [Motion sensor](Motion-sensor) page for more details.

## Auto-discovery
By default, the plugin will automatically discover all your DingZ and supported myStrom devices -- provided they are in the same network and UDP broadcast is not inhibited by your network equipment. This is the easiest way and works reliably. 

However, if you have a different setup, e.g. if your IoT devices reside on a [different network segment](https://en.wikipedia.org/wiki/Network_segmentation) for security reasons, or if you want to better control which devices are integrated via the Homebridge instance where the plugin is running, you can turn this off and add the devices manually.

## Callback port and hostname override
In order to implement [DingZ buttons](Dingz-buttons) and [myStrom WiFi buttons](myStrom-buttons), the plugin exposes an HTTP server. Every time the user or her cat pushes a button, it will send a request to that address and port. By default, we use the hostname of the server where Homebridge is running and port `180081`. 

If you have other services listening on the same port, or if you want to run several Homebridge instances along each other (e.g. for testing new versions of plugins), you might want to change this to a different port.

Depending on your setup or your needs, the hostname that the plugin detects might not be the right one. If you encounter significant delays or no button actions at all in HomeKit, you might also want to explicitly set the hostname/IP address that is used to set-up the DingZ.

**IMPORTANT** : The plugin will attempt to set the callback URL of the DingZ to the correct address itself. If you change the port and/or the hostname setting *after* you have installed the plugin and restarted Homebridge, you might end up with the DingZ calling the old and the new URL:PORT combination at the same time. You should then reset the callback URLs of the DingZ (see below), otherwise you risk significant delays in HomeKit's response when the buttons are pushed. 

### How to manually reset the callback URLs
You can reste the Callback URLs quite easily In case you have issues with the callbacks or want to start from scratch, you can reset the configuration of the DingZ related to the Homebridge plugin via the following commands in your terminal:

```bash
$ curl -X POST http://your-dingz/api/v1/action
$ curl -X POST http://your-dingz/api/v1/action/pir/single
```
**This will also break other integrations you might have set-up**. Please have a look at the [API documentation](https://documenter.getpostman.com/view/11123877/Szf55A3X?version=latest#c2cbb044-d92f-4dc4-ab5a-40b7ca03d0e9) for more details on how this work.

