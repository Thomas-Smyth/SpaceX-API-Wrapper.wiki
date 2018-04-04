By default, this wrapper will return the parsed JSON data returned by the API. This can be disabled by initialising the module with the option `parseJSON` set to `false`:
```js
let SpaceX = new SpaceXAPI({
    parseJSON: false
});
```

For requests for data on the company or a specific rocket, capsule, launchpad, launch or part the wrapper will return a single object containing the information about the specific topic.

For requests of multiple rockets, capsules, launchpads, launches or parts the wrapper will return an array of objects containing the information about each topic. 
