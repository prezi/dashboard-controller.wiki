If required, users can utilize [mitmproxy](https://mitmproxy.org/) to access secured domains. 

# mitmproxy

Install [mitmproxy](https://mitmproxy.org/doc/install.html) on the proxy device. 

[Install your mitmproxy's certificate authority](https://mitmproxy.org/doc/ssl.html) on the slave device. 

Create a Python script, something like proxyConfig.py. The script should contain the following, 

```python
def request(context, flow):
    if flow.request.pretty_host(hostheader=True).endswith("prezi.com"):
        flow.request.headers["Authorization"] = ["THIS IS AN AUTHORIZATION HEADER"]
```

Replace "THIS IS AN AUTHORIZATION HEADER" with your header string. 

Run mitmproxy with the command

    $ mitmproxy -s proxyConfig.py 

# Slave

At slave start up, configure the slaves with the flag -proxy=[proxy_IP_address]:8080. By default, mitmproxy runs on port 8080.

Proxy only works on Linux. 
Proxy only works on devices that don't require password with sudo commands. 

