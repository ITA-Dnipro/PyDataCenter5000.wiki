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

# Running Agent Tasks in an Event Loop Using `shrapnel`

- To be able to run agent tasks asynchronously, you must install `shrapnel`. To that end, I've **updated out install script `install-dependencies.sh` with respective installation logic**. The script has been tested on a x86-64 VM running Ubuntu 20.04 and in Docker with Ubuntu 18.04. When running the install script - manually or via Vagrant - you must set environmental variable `INSTALL_CORO` to `true`. 
- In case `shrapnel` is not installed, **agent interface remains unchanged and should run as before**.
- **Your agent cannot schedule coroutines - `AgentSupervisor` can.** To schedule asynchronous task, you can use the `AgentSupervisor` interface. It could go like something like this:

```python
from agents import DNSAgent  # We could use any other agent for this demo
from agents.supervisor import AgentSupervisor

agent = DNSAgent.from_config_file()
agent.collect_metadata()

supervisor = AgentSupervisor(agent)  # supervisor is always bound to an agent

# Assume we have callables fetch_command and execute_command that are based upon the agent
# basic functionality and implement sending a GET request to controller and, if command is received,
# adding it to agent's command queue. execute_command waits for commands to appear in the
# queue and then attempts to execute them on the server.
supervisor.schedule(fetch_command, interval=5, credentials=credentials)
supervisor.schedule(execute_command, interval=5, timeout=2)

supervisor.schedule_exit()

supervisor.start()
```
Note the `interval` and `timeout` arguments in `supervisor.schedule`. `interval` defines for how long the coroutine yields control to the event loop between attempting to execute the task. If it does not yield at all - that's bad. Your event loop might get blocked by this coroutine running non-stop. `timeout` argument is also pretty important and useful. To increase efficiency of your program, you may want to schedule some tasks with timeout. If their coroutines fail to return within the allocated time interval, the timeout will be logged, and the coroutine will be forced to yield control.

`supervisor.schedule_exit` is also a coroutine, although you can't have it execute custom tasks. Its responsibility is to periodically check whether supervisor still has some coroutines scheduled and if not, terminate the event loop.

Finally, `supervisor.start` starts the event loop.
- `AgentSupervisor` has its own coroutine queue that you can access at `supervisor.coros`. It is used to keep track of active tasks. Each coroutine is responsible for unscheduling its own task.
- Note that `supervisor.schedule` has an optional argument `weak` whose default value is `False`. By analogy with weak references in Python, weak coroutines are not tracked by the supervisor, i.e., do not block the termination of the event loop. Use this flag with care.
- Agents now also contain a `shrapnel` object used to keep track of pending controller commands - `queue` (of type `coro.event_queue`). This is a C-based timestamped event queue. However, if you wish to use agents without `coro` - it is a possibility. `queue`  is implemented using lazy import of `coro`.

# Testing

## Integration Tests

Assuming you're in the root of `PyDataCenter5000`, you'd typically run integration tests as follows:

```bash
python -m pytest -c agents/pytest.ini -m 'integration' --boxed agents
```



## Running Agents tests with and without Coverage

The provided commands will run tests while excluding those marked with coro.

Run the following command to test `agents_infra` with coverage and display missing lines inline in the terminal:

```bash
python -m pytest -m 'not coro' --cov=agents_infra --cov-report=term-missing agents_infra
```

Run the following command to generate an HTML coverage report:

```bash
python -m pytest -m 'not coro' --cov=agents_infra --cov-report=html agents_infra
```

The HTML report is saved in the `agents_infra/htmlcov` directory. The directory is available on the local machine; open any of the `.html` files in a browser to view the report.

To run tests without coverage:

```bash
python -m pytest -m 'not coro' agents_infra
```

This runs the test suite without generating any coverage data.
