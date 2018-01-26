
#### Review these tips to maximize functionality and enjoyment out of the IoT extension

**Tip#0** Append --help or -h to a command group or command for more information.

- For command groups this will reveal the target group commands
- For commands this will reveal information about parameters and may include usage examples.

**Tip#1** Many commands require the default policy to exist on the target resource which is being manipulated. For example IoT Hub based commands commonly look for the iothubowner policy. This behavior will change in a future update.

**Tip#2** For command parameters that take JSON, for example the `az iot hub device-twin update` command's `--set` parameter, JSON input is different between CMD/Powershell and Bash like shells.

The following should work with _Bash_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags='{"location":{"region":"US"}}'`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{\"location\":{\"region\":\"US\"}}"`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{'location':{'region':'US'}}"`

The following should work with _CMD/Powershell_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags='{\"location\":{\"region\":\"US\"}}'`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{'location':{'region':'US'}}"`

**Tip#3** To see more data and debug information from running commands append the `--debug` switch to the command before executing.

**Tip#4** In order to remove a property from Twin _desired properties_ or _tags_ assign the value of the target property to `'null'`. This is due to service side behavior.

Here is how you would remove the 'storeId' property from `tags.location` in `{"tags":{"location":{"region":"US", "storeId":12345}}}`

`az iot hub device-twin update -n myhub -d sensor1 --set tags.location.storeId='null'`