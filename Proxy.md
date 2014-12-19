If required, users can utilize [mitmproxy](https://mitmproxy.org/) to access secured domains. 

Proxy features have only been optimized to run on Raspbian devices that do not require a password for sudo commands. 

### mitmproxy

Install [mitmproxy](https://mitmproxy.org/doc/install.html) on the proxy device. 

Create a Python script, something like proxyConfig.py. The script should contain the following, 

```python
def request(context, flow):
    if flow.request.pretty_host(hostheader=True).endswith("prezi.com"):
        flow.request.headers["Authorization"] = ["THIS IS AN AUTHORIZATION HEADER"]
```

Replace "THIS IS AN AUTHORIZATION HEADER" with your header string. 

Run mitmproxy with the command

    $ mitmproxy -s proxyConfig.py 

### Slave

[Install your mitmproxy's certificate authority](https://mitmproxy.org/doc/ssl.html) on the slave device.

Configure the slave device to use the proxy as a default gateway or configure the device to forward all HTTP/HTTPS requests to the proxy. 

At slave start up, configure the slaves with the flag -proxyURL=[proxy_IP_address]:8080. By default, mitmproxy runs on port 8080.

