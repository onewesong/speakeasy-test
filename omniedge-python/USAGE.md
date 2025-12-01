<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
from omniedge import Omniedge
import os


with Omniedge(
    bearer_auth=os.getenv("OMNIEDGE_BEARER_AUTH", ""),
) as o_client:

    res = o_client.post_chat_completions(model="CTS", messages=[
        {},
    ], temperature=0.7, stream=False)

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from omniedge import Omniedge
import os

async def main():

    async with Omniedge(
        bearer_auth=os.getenv("OMNIEDGE_BEARER_AUTH", ""),
    ) as o_client:

        res = await o_client.post_chat_completions_async(model="CTS", messages=[
            {},
        ], temperature=0.7, stream=False)

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->