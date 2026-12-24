# Headless Browser Review Screenshots — Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative only — load-bearing lines; replace `<...>` placeholders.

## Launch

```powershell
pip install --target <scratch>\pylib websocket-client
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new `
  --remote-debugging-port=9222 --user-data-dir=<scratch>\edge-profile about:blank
```

## Capture script outline (Python)

```python
import sys, json, base64, time, urllib.request
sys.path.insert(0, r"<scratch>\pylib")
import websocket

opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))  # bypass system proxy for local calls
page = [t for t in json.load(opener.open("http://127.0.0.1:9222/json", timeout=10)) if t["type"] == "page"][0]
ws = websocket.create_connection(page["webSocketDebuggerUrl"])
# send(method, params) -> increments an id, sends JSON, reads until the matching id ... 

send("Emulation.setDeviceMetricsOverride", {"width": 390, "height": 844, "deviceScaleFactor": 3, "mobile": True})
send("Page.navigate", {"url": "<url>"}); time.sleep(2)

overflow = evaluate("document.documentElement.scrollWidth")   # > 390 means horizontal overflow

# full-page only: scroll in steps, then wait for images
evaluate("(async()=>{for(let y=0;y<document.body.scrollHeight;y+=innerHeight){scrollTo(0,y);await new Promise(r=>setTimeout(r,200))}scrollTo(0,0)})()")
evaluate("[...document.images].filter(i=>i.getAttribute('src')).every(i=>i.complete&&i.naturalWidth>0)")  # poll until true

shot = send("Page.captureScreenshot", {"format": "png", "captureBeyondViewport": False})  # True for full-page
open("<page>-390.png", "wb").write(base64.b64decode(shot["data"]))
```

## Close the real browser

```python
browser_ws = json.load(opener.open("http://127.0.0.1:9222/json/version", timeout=10))["webSocketDebuggerUrl"]
b = websocket.create_connection(browser_ws)
b.send(json.dumps({"id": 1, "method": "Browser.close"}))
```

Killing the launcher `msedge` process is not enough: the real headless browser keeps the port and its cache, and the next run reuses both.
