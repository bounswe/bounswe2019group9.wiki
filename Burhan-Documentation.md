## Language Detection from IP

Returns predicted language of IP.

## Usage
Url extension: `<ip>` to get language of the ip or 'check' to get Language of the requester.

```json
{"ip": "193.140.194.16", "Language": "Turkish"}
```

Language is returned as the name of the Language in English, can be returned in Native Language too but requires some special character handling. So it is returned in English for now.