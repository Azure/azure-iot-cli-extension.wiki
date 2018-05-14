The CLI IoT extension makes heavy use of swagger specs via [autorest](https://github.com/Azure/autorest).

Below is an example autorest config template to place in a ```config.md```

# My API
> see https://aka.ms/autorest

## Configuration

```yaml
input-file: <input swagger>.json
namespace: <namespace>

python:
  - output-folder: Azure.Python
    azure-arm: true
    license-header: MICROSOFT_MIT
```