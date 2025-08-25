## Normal Remote Devices
* Designed for [pywidevine](https://github.com/devine-dl/pywidevine) and [pyplayready](https://git.gay/ready-dl/pyplayready)'s serve feature.
```json
{
    "type": "WIDEVINE",
    "device_name": "public",
    "device_type": "ANDROID",
    "host": "https://cdrm-project.com/remotecdm/widevine",
    "name_override": "CDRM-Project Public Widevine API",
    "secret": "CDRM",
    "security_level": 3,
    "system_id": 22590
}
```
* `type`: `WIDEVINE` or `PLAYREADY`, assumes `WIDEVINE` if omitted.
* `device_name`* (or `name`): Device name
* `device_type` (Widevine only): `ANDROID` or `CHROME`
* `host`*: The base URL of the remote server
* `name_override`: Device name to show in the remote devices list in the Vineless panel, will use `${host}/${device_name}` if omitted.
* `secret`: The secret key to use for your remote device
* `security_level`*: WV: `1` (L1), `2` (L2), or `3` (L3), PR: `"150"` (SL150), `"2000"` (SL2000), or `"3000"` (SL3000)
* `system_id` (Widevine only): The Widevine system ID of your remote device
* `*` denotes a required field

## Vineless SuperGeneric Remote Devices
* In addition to the above items, you can provide an additional `sg_api_conf` field with an object containing the following data.
* Designed for remote devices that are not compatible with the pywidevine or pyplayready's remote API spec.

WIP