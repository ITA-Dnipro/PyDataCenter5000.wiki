A server agents is a program that runs on a server and performs the following task:

...

## How to work with agents

The most convenient way to create an agent is via a **config file**.

Let's consider a minimal example of an SMTP server agent. First, we set up our configuration `.ini` file as follows:

```ini
[server]
name=my_smtp_server
port=25
processes=postfix,sendmail
interface=en0  # Assume we are on MacOS

[controller]
url=http://my/controller/url
```

Then, in Python code, we'll instantiate the agent itself:

```python
from agents.smtp import smtp

# Here, we instantiate an agent using parameters set in the config file above.
# If needed, we can pass a value to an optional argument `log_path`. By default,
# logs will be dumped to `agents/smtp/logs` (or `agents/dns/logs` etc.).
agent = smtp.SMTPAgent.from_config_file(filename='path/to/my/config/file')

# Next, we tell our agent to attempt collection metadata from a server. The metadata
# includes the OS type, hostname, IP address, uptime, and timestamp.
agent.collect_server_metadata()

# Finally, we can view the metadata, dump it to a file or forward it to controller.
status = agent.status_to_dict()  # status will contain a dictionary with metadata

agent.status_to_txt()  # dump status to the log file

# While token-based authentication is not yet implemented, `api_key` will become
# important later on. 
agent.status_to_controller(api_key=<...>)
```

Alternatively, you can create a fully operational agent without a config file. Let's look at an example of a DNS agent this time:

```python
from agents.dns import dns

# Here, we use default values for `port` and `processes`. For `interface`, we assume
# we are on a modern Linux OS.
agent = dns.DNSAgent(
    server_name='my_dns_server',
    interface='enp0s3',
    controller_url='http://my/controller/url',
)

# We now have to set up logging manually.
agent.setup_logging()

agent.collect_server_metadata()
```

# Testing

## Integration Tests

Assuming you're in the root of `PyDataCenter5000`, you'd typically run integration tests as follows:

```bash
python -m pytest -c agents/pytest.ini -m 'integration' --boxed agents
```