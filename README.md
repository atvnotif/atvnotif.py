# atvnotif

[![PyPI](https://img.shields.io/pypi/v/atvnotif)](https://pypi.org/project/atvnotif/)
[![Supported Python Versions](https://img.shields.io/pypi/pyversions/atvnotif)](https://pypi.org/project/atvnotif/)
[![License](https://img.shields.io/github/license/atvnotif/atvnotif.py)](https://github.com/atvnotif/atvnotif.py/blob/main/LICENSE)

A Python client library for sending encrypted notifications to the **Android TV Notifier** app (`com.smrtprjcts.atvnotif`).

## Installation

```bash
pip install atvnotif
```

## Usage

```python
import asyncio
from atvnotif import ATVNotifier, Position, Priority

async def main():
    # Replace with your TV's IP address and pairing code (remove hyphens or leave them, the library cleans it)
    notifier = ATVNotifier("192.168.1.100", "1234-5678-ABCD")
    
    await notifier.async_notify(
        message="Someone is at the door!",
        title="Doorbell Alert",
        duration=10,
        position=Position.TOP_RIGHT,
        priority=Priority.HIGH,
        notif_sound=True
    )

if __name__ == "__main__":
    asyncio.run(main())
```

### Options

`position` and `priority` take the enums below (plain integers and numeric strings still work; an
unknown value raises `ValueError` instead of being sent to the TV).

| `Position` | Value | | `Priority` | Value |
| :--- | :---: | --- | :--- | :---: |
| `TOP_RIGHT` (default) | 0 | | `LOW` | 0 |
| `TOP_LEFT` | 1 | | `DEFAULT` (default) | 1 |
| `BOTTOM_RIGHT` | 2 | | `HIGH` | 2 |
| `BOTTOM_LEFT` | 3 | | | |

