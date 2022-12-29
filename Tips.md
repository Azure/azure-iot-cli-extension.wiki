
#### Review these tips to maximize functionality and enjoyment out of the IoT extension

**Tip#0**

Append --help or -h to a command group or command for more information.

- For command groups this will reveal the target group commands
- For commands this will reveal information about parameters and may include usage examples.


**Tip#1**

Many commands require the default policy to exist on the target resource which is being manipulated. For example IoT Hub based commands commonly look for the iothubowner policy. This behavior will change in a future update.


**Tip#2**

For command parameters that take **inline** JSON, for example the `az iot hub device-twin update` command's `--set` parameter, JSON input is different between CMD, Powershell and Bash like shells.

#### Example update operations

The following should work with _Bash_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags='{"location":{"region":"US"}}'`

`az iot hub device-twin update -n myhub -d sensor1 --set tags={\"location\":{\"region\":\"US\"}}`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{\"location\":{\"region\":\"US\"}}"`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{'location':{'region':'US'}}"`


The following should work with _PowerShell_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags='{\"location\":{\"region\":\"US\"}}'`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{'location':{'region':'US'}}"`


The following should work with _CMD_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags={\"location\":{\"region\":\"US\"}}`

`az iot hub device-twin update -n myhub -d sensor1 --set tags="{\"location\":{\"region\":\"US\"}}"`


**Tip#3**

In order to remove a property from Twin _desired properties_ or _tags_ assign the value of the target property to `'null'`.

Here is how you would remove the 'storeId' property from `tags.location` in `{"tags":{"location":{"region":"US", "storeId":12345}}}`

_Bash_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags.location.storeId='null'`

_PowerShell_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags.location.storeId='null'`

`az iot hub device-twin update -n myhub -d sensor1 --set tags.location.storeId="null"`

_CMD_:

`az iot hub device-twin update -n myhub -d sensor1 --set tags.location.storeId="null"`


**Tip#4**

To see more data and debug information from running commands append the `--debug` switch to the command before executing.

**Tip#5**

#### Use quotation mark properly for command continuation

When you work with Azure CLI commands, be aware of how your shell uses quotation marks and escapes characters.

For example, when the command contains inline json such as:

`{"key" : "value"}`

* For bash inline json format use `'{"key" : "value"}'` and \ (backslash) for command continuation:

* For powershell inline json format use `'{\"key\":\"value\"}'` and ` (tilde) for command continuation:

* For cmd inline json format use `"{\"key\":\"value\"}"` and ^ (caret) for command continuation:

* For file based json input use `"@/path/to/file"`. File based input avoids shell quotation issues.

For more information, please take a look at [Use quotation marks in parameters](https://learn.microsoft.com/en-us/cli/azure/use-cli-effectively?tabs=bash%2Cbash2#use-quotation-marks-in-parameters).