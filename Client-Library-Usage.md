- The client does *not* have Base (Toon/OTP/ShowBase) access. The server does, however.

You will need to have the Render Server (``SnapshotRenderServer``) running as a separate process. The server communicates based on the websockets protocol and sends/receives data in JSON format. If in a hurry, you can generate a generic render configuration:
```python
from modtools.extensions.toon_snapshot.snapshot import RenderSettings
renderConfig = RenderSettings.RenderSettings().renderConfig
```

Example client request:
```python
import asyncio
import json
from modtools.extensions.toon_snapshot import ToonSnapshotClient
from modtools.extensions.toon_snapshot.snapshot.RenderEnums import *

renderConfig = {
    "RENDER_TYPE": RenderType.Toon,
    # ....
}


asyncio.get_event_loop().run_until_complete(ToonControllerClient.requestRender(renderConfig))
msg = json.loads(ToonControllerClient.response)
```

Since ``msg`` returns a Dictionary, we can send and receive extra data to process. This is especially useful when wanting to perform some operation within the codebase.
```
image_path = msg["RENDER_IMAGE"]  # returns a string to relative file path of outputted render image
```
