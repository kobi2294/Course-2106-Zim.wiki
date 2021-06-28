## Day 05 - RxJS Operators
### Projects
|     |     |
| --- | --- |
| [rxjs-colors](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2005/rxjs-colors) | Colors search engine using rxjs operators |

### Introduction to `RxJS` operators
* We talked about the concept of operators in math, strings and arrays
* We understood that RxJS operators create observables. 
* We saw 4 documentation web sites that serve as reference guide for reactive operators
    * [ReactiveX docs](http://reactivex.io/)
    * [RxJS docs](https://rxjs-dev.firebaseapp.com/)
    * [Rx Marbles](https://rxmarbles.com/)
    * [Rx Marble Visualizer](https://rxviz.com/)
* We covered some simple factory operators:
    * [interval](https://rxjs.dev/api/index/function/interval)
    * [of](https://rxjs.dev/api/index/function/of)
    * [from](https://rxjs.dev/api/index/function/from)
* We covered some pipeable operators
    * [map](https://rxjs.dev/api/index/function/map)
    * [filter](https://rxjs.dev/api/index/function/filter)
    * [take](https://rxjs.dev/api/index/function/take)
    * [takeLast](https://rxjs.dev/api/index/function/takeLast)
    * [takeWhile](https://rxjs.dev/api/index/function/takeWhile)
    * [takeUntil](https://rxjs.dev/api/index/function/takeUntil)
    * [skip](https://rxjs.dev/api/index/function/skip)
    * [skipLast](https://rxjs.dev/api/index/function/skipLast)
    * [skipWhile](https://rxjs.dev/api/index/function/skipWhile)
    * [skipUntil](https://rxjs.dev/api/index/function/skipUntil)
    * [mapTo](https://rxjs.dev/api/index/function/mapTo)
    * [distinct](https://rxjs.dev/api/index/function/distinct)
    * [distinctUntilChanged](https://rxjs.dev/api/index/function/distinctUntilChanged)
    * [delay](https://rxjs.dev/api/index/function/delay)
    * [mergeAll](https://rxjs.dev/api/index/function/mergeAll)
    * [mergeMap](https://rxjs.dev/api/index/function/mergeMap)
    * [switchAll](https://rxjs.dev/api/index/function/switchAll)
    * [switchMap](https://rxjs.dev/api/index/function/switchMap)
* We have covered some combining operators
    * [merge](https://rxjs.dev/api/index/function/distinct)
    * [combineLatest](https://rxjs.dev/api/index/function/combineLatest)

### Colors Search app using rx operators
* We created an example that uses observable to convert color search keyword into a list of matching results (colors)
* We Understood that the `map` operator cannot be used when we apply an asyncronous function on each event because it creates an Observable of Promises
* We saw how to use `mergeMap` and `switchMap` as asynchronous alternative for map when using async projections
    - `mergeMap(x => observable)` is actually short for `map(x => observable), mergeAll()`
    - `switchMap(x => observable)` is actually short for `map(x => observable), switchAll()`
* We understood the difference between [mergeMap](https://rxjs-dev.firebaseapp.com/api/operators/mergeMap) and [switchMap](https://rxjs-dev.firebaseapp.com/api/operators/switchMap)

