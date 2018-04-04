Some functions allow the use of filters. Filters must be passed to the function as an object containing valid filter options for the API. Valid filter options can be found in the relevant sections of the [API's documentation](https://github.com/r-spacex/SpaceX-API/wiki) on their [Github Page](https://github.com/r-spacex/SpaceX-API/).

Example:
```js
filters = {
    launch_year: 2017,
    rocket_id: 'falcon9',
    core_reuse: true,
    core_serial: 'B1029'
};

SpaceX.getAllLaunches(filters, function(err, info){

});
```