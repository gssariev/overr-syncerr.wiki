Overr-Syncerr supports 2 instances of each Radarr, Sonarr and Bazarr service - 4K and non-4K. 
The examples below focus on the non-4K, but the process is the same in both cases.

<details>
  <summary>Radarr</summary>
Replace the placeholder text with your Radarr instance IP address and API key.

You can find your API key navigating to Settings -> General -> API Key in your Radarr instance.
```
RADARR_API_KEY: "YOUR_RADARR_API_KEY"
RADARR_URL: "http://RADARR_IP:RADARR_PORT/api/v3" #Example: "http://192.168.0.101:7878/api/v3"
```
</details>

<details>
  <summary>Sonarr</summary>
Replace the placeholder text with your Sonarr instance IP address and API key. 

You can find your API key navigating to Settings -> General -> API Key in your Sonarr instance.

```
SONARR_API_KEY: "YOUR_RADARR_API_KEY"
SONARR_URL: "http://RADARR_IP:RADARR_PORT/api/v3" #Example: SONARR_URL: "http://192.168.0.101:7878/api/v3"
```
</details>
<details>
  <summary>Bazarr</summary>
Replace the placeholder text with your Bazarr instance IP address and API key. 

You can find your API key navigating to Settings -> General -> API Key in your Bazarr instance.
```
BAZARR_API_KEY: "YOUR_RADARR_API_KEY"
BAZARR_URL: "http://RADARR_IP:RADARR_PORT/api/v3" #Example: BAZARR_URL: "http://192.168.0.101:6767/api"
```
</details>

<details>
  <summary>Overrseerr/Jellyseerr</summary>
Replace the placeholder text with either your Overrseerr or Jellyseerr instance IP address and API key. 

You can find your API key navigating to Settings -> General -> API Key in your Overseerr/Jellyseerr instance.
```
OVERSEERR_API_KEY: "YOUR_OVERSEERR_API"
OVERSEERR_URL: "http://YOUR_OVERSEERR_URL:OVERSEERR_PORT/api/v1" #Example: OVERSEERR_URL: "http://192.168.0.101:5055/api/v1"
```
</details>
