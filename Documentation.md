
<div align="center">
    <p>
		<a href="https://npmjs.com/package/hdapi.js"><img src="https://nodei.co/npm/hdapi.js.png?downloads=true&stars=false"/></a>
		<br>
		<br>
		<a href="https://discord.gg/GnwnMpB"><img src="https://discordapp.com/api/guilds/480207403992743937/embed.png"/></a>
		</p>
</div>


## Installation
```bash
npm install hdapi.js
```


### Creating new HD api options
```js
new HDapi(options)
```
|  PARAMETER |  TYPE |  OPTIONAL |  DESCRIPTION |
|---|---|---|---|
|  options |  HDapiOptions |   |  The options for access to the API |
|  options.clientID |  [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) |   |  Your bot ID |
|  options.ownerID |  [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) |   |  Your ID |
***

### METHODS 
```js
.getBot(ID)
```
|  PARAMETER |  TYPE |  OPTIONAL |  DESCRIPTION |
|---|---|---|---|
|  ID |  [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  |   |  The bot id will be used to get the data |