# yellowbox-logstash

Yellowbox service that runs a fake [Logstash](https://www.elastic.co/logstash) server for black-box tests. It accepts TCP connections and records the logs it receives in the `json_lines` format. Derived from [Yellowbox](https://github.com/biocatchltd/yellowbox) (`yellowbox.extras.logstash`).

## Installation

```bash
pip install yellowbox-logstash
```

Python 3.14 or later is required. The server runs in a thread of the test process, so Docker is not needed to run it.

## Usage

```python
import socket
import time

from yellowbox_logstash import FakeLogstashService


def test_black_box():
    with FakeLogstashService().start() as logstash:
        # usually your application's Logstash handler sends the logs
        with socket.create_connection((logstash.local_host, logstash.port)) as s:
            s.sendall(b'{"message": "oh no", "level": "ERROR"}\n')
        time.sleep(0.1)  # wait for the service to process the message

        logstash.assert_logs("ERROR")
        assert logstash.records[0]["message"] == "oh no"
```

Use `local_host` to connect from the host, and `container_host` from a Docker container, both with `port`.

## License

MIT. See [LICENSE](LICENSE).
