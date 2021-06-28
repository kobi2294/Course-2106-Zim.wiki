## Day 05 - RxJS Operators
### Projects
|     |     |
| --- | --- |
| [rxjs-colors](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2005/rxjs-colors) | Colors search engine using rxjs operators |
| [ex4-solution](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2005/ex4-solution) | Solution to exercise 4 |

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
    * [map](https://rxjs.dev/api/operators/map)
    * [filter](https://rxjs.dev/api/operators/filter)
    * [take](https://rxjs.dev/api/operators/take)
    * [takeLast](https://rxjs.dev/api/operators/takeLast)
    * [takeWhile](https://rxjs.dev/api/operators/takeWhile)
    * [takeUntil](https://rxjs.dev/api/operators/takeUntil)
    * [skip](https://rxjs.dev/api/operators/skip)
    * [skipLast](https://rxjs.dev/api/operators/skipLast)
    * [skipWhile](https://rxjs.dev/api/operators/skipWhile)
    * [skipUntil](https://rxjs.dev/api/operators/skipUntil)
    * [mapTo](https://rxjs.dev/api/operators/mapTo)
    * [distinct](https://rxjs.dev/api/operators/distinct)
    * [distinctUntilChanged](https://rxjs.dev/api/operators/distinctUntilChanged)
    * [delay](https://rxjs.dev/api/operators/delay)
    * [mergeAll](https://rxjs.dev/api/operators/mergeAll)
    * [mergeMap](https://rxjs.dev/api/operators/mergeMap)
    * [switchAll](https://rxjs.dev/api/operators/switchAll)
    * [switchMap](https://rxjs.dev/api/operators/switchMap)
* We have covered some combining operators
    * [merge](https://rxjs.dev/api/index/function/merge)
    * [combineLatest](https://rxjs.dev/api/index/function/combineLatest)

### Colors Search app using rx operators
* We created an example that uses observable to convert color search keyword into a list of matching results (colors)
* We Understood that the `map` operator cannot be used when we apply an asyncronous function on each event because it creates an Observable of Promises
* We saw how to use `mergeMap` and `switchMap` as asynchronous alternative for map when using async projections
    - `mergeMap(x => observable)` is actually short for `map(x => observable), mergeAll()`
    - `switchMap(x => observable)` is actually short for `map(x => observable), switchAll()`
* We understood the difference between [mergeMap](https://rxjs-dev.firebaseapp.com/api/operators/mergeMap) and [switchMap](https://rxjs-dev.firebaseapp.com/api/operators/switchMap)

