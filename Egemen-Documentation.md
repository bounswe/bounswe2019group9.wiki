### _6.8. Inappropriate Word Detection_
---
For your questions, please contact the developer, [Egemen Gol](https://github.com/bounswe/bounswe2019group9/wiki/Egemen-G%C3%B6l)

Swear detection in english language.

Url extension: `/noswear/plain/<text>` or `/noswear/json/<text>`

##### Example

`noswear/json/This%20is%20my%20fucking%20sentence.`
```json
{
	"wasSwearing": true,
	"censored": "This is my ******* sentence."
}
```

`noswear/plain/This%20is%20my%20sentence.`
```
This is my ******* sentence.
```

`noswear/json/Pretty%20standard`
```json
{
	"wasSwearing": false,
	"censored": "Pretty standard"
}
```

`noswear/plain/Pretty%20standard`
```
Pretty standard
```