## Installation
To install via `npm` use:
`npm i spacex-api-wrapper`

## Basic Usage

To use the wrapper, require the module and initialise the module:
```js
const SpaceXAPI = require('SpaceX-API-Wrapper');

let SpaceX = new SpaceXAPI();

SpaceX.getCompanyInfo(function(err, info){
    console.log(info);
});
```

During initialisation of the module, a settings object may be passed to adjust the module's behaviour. For example:
```js
let SpaceX = new SpaceXAPI({
    parseJSON: false
});
```

## Settings:
| Query Strings  | Description |
| ------------- | ------------- |
| host | Defaults to the official API host, however, may be adjusted to connect to private API hosting |
| SSL | Defaults to `true`, but may be turned off if you so desire (No thoroughly tested!) |
| parseJSON | Defaults to `true`, however, may be disabled if you wish for the wrapper to return API's response as string |