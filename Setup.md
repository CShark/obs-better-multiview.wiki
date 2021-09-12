# Requirements
To run this application you need to have:
* OBS >= 27.0.0
* OBS WebSocket >= 4.9.1
* [.net 5 runtime for desktop apps](https://dotnet.microsoft.com/download/dotnet/5.0/runtime)

# Configuration
Some permanent settings can't be set in the UI yet, so they need to be configured by hand. Open the `settings.json` and edit the Connection-parameters for OBS. Alternatively you can set a different language (de or en) and the LogLevel (Verbose, Debug, Information)

```json
{
  "LogLevel": "Information",
  "Language": "en",
  "Connection": {
    "IP": "127.0.0.1",
    "Port": 4444,
    "Password": null,
    "Process": "obs64"
  },
  "HiddenPlugins": [
    "KNX"
  ]
}
```