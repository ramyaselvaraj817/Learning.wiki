### 1. [Check if Object Instance of Class](https://leetcode.com/problems/check-if-object-instance-of-class/)

```javascript

var checkIfInstanceOf = function(obj, classFunction) {
    const prototype = classFunction?.prototype;
    while( obj !== null && obj!== undefined){
        obj = Object.getPrototypeOf(obj);
        if( obj === prototype ) return true;
    }
    return false;
};



```
### 2. [Array Prototype Last](https://leetcode.com/problems/array-prototype-last/)

```javascript
Array.prototype.last = function() {
  return this.length===0? -1 : this[this.length - 1];
};

```

### 3. [Counter](https://leetcode.com/problems/counter/)

```javascript
var createCounter = function(n) {
    let counter = n;
    return () => {
        return counter++;
    };
};

```

### 4. [Sleep](https://leetcode.com/problems/sleep/)

```javascript
async function sleep(millis) {
    await new Promise(resolve => setTimeout(resolve, millis))
}
```

### 5. [Memoize](https://leetcode.com/problems/memoize/)

```javascript
function memoize(fn) {
    const cache = {};
    return function(...args) {
        const key = JSON.stringify(args);

        if(key in cache) return cache[key];

        const result = fn.apply(this, args)
        cache[key] = result;
        return result;
    }
}

```

### 6. [Apply Transform Over Each Element in Array](https://leetcode.com/problems/apply-transform-over-each-element-in-array/)

```javascript

var map = function(arr, fn) {
    let newarr = []
    for( let i=0; i< arr.length; i++){
        newarr.push(fn(arr[i], i))
    }
    return newarr
};

```

### 7. [Function Composition](https://leetcode.com/problems/function-composition/)

```javascript
var compose = function(functions) {
    if( functions.length === 0)
	return function(x) {
        return x;
    }

    return functions.reduceRight(function(prev, next){
        return function(x){
            return next(prev(x))
        }
    })
};

```

### 8. [Add Two Promises](https://leetcode.com/problems/add-two-promises/)

```javascript
var addTwoPromises = async function(promise1, promise2) {
    const [value1, value2] = await Promise.all([promise1, promise2]);
    return value1 + value2;
};

```

### 9.[Timeout Cancellation](https://leetcode.com/problems/timeout-cancellation/)

```javascript
var cancellable = function(fn, args, t) {
    let timeoutHandle = setTimeout(()=>fn(...args), t);
    return ()=> clearTimeout(timeoutHandle);
};

```

### 10. [Interval Cancellation](https://leetcode.com/problems/interval-cancellation/)

```javascript

var cancellable = function(fn, args, t) {
    fn(...args)
    let timeoutHandle = setInterval(()=> fn(...args), t);
    return ()=>clearInterval(timeoutHandle)
};

```

### 11. [Promise Time Limit](https://leetcode.com/problems/promise-time-limit/)

```javascript

var timeLimit = function(fn, t) {
	return async function(...args) {
        const original = fn(...args);

        const timeoutPromise = new Promise((_, reject)=>{
            setTimeout(()=> {reject('Time Limit Exceeded')}, t)
        })

        return Promise.race([original, timeoutPromise])
    }
};

```

### 12. [Cache With Time Limit](https://leetcode.com/problems/cache-with-time-limit/)


```javascript
// Define a constructor function for the TimeLimitedCache class.
var TimeLimitedCache = function() {
    // Initialize an empty Map to store cached key-value pairs and their timeouts.
    this.cache = new Map();
};


TimeLimitedCache.prototype.set = function(key, value, duration) {
    // Check if the key already exists in the cache.
    const valueInCache = this.cache.get(key);

    // If the key already exists, clear the existing timeout to prevent expiration.
    if (valueInCache) clearTimeout(valueInCache.timeout);

    // Set a new timeout that will delete the key from the cache after the specified duration.
    const timeout = setTimeout(() => this.cache.delete(key), duration);

    // Associate the key with an object containing the value and the newly created timeout.
    this.cache.set(key, { value, timeout });

    // Return true if a value was already present for the key (indicating an update), otherwise false.
    return Boolean(valueInCache);
};


TimeLimitedCache.prototype.get = function(key) {
    // Check if the cache contains the given key.
    // If the key exists, return the associated value; otherwise, return -1.
    return this.cache.has(key) ? this.cache.get(key).value : -1;
};

TimeLimitedCache.prototype.count = function() {
    // Return the size of the cache, which represents the count of non-expired keys.
    return this.cache.size;
};

```

### 13. [Debounce](https://leetcode.com/problems/debounce/)

```javascript
// Define a debounce function that limits the rate of invoking a given function.
// @param {function} fn - The function to be debounced.
// @param {number} t - The time threshold (in milliseconds) before invoking the function.
// @return {function} - Returns a debounced version of the input function.
var debounce = function(fn, t) {
    // Initialize a timer variable to keep track of the timeout.
    let timer;
    
    // Return a new function that represents the debounced version of the input function.
    return function(...args) {
        // Clear any previous timeout to prevent the function from being invoked.
        clearTimeout(timer);
        
        // Set a new timeout that will invoke the function after the specified time threshold.
        timer = setTimeout(() => fn(...args), t);  
    };
};
```

### 14. [ Execute Asynchronous Functions in Parallel](https://leetcode.com/problems/execute-asynchronous-functions-in-parallel/)


```javascript
var promiseAll = async function(functions) {
    try {
        const results = await Promise.all(functions.map(fn => fn()));
        return results;
    } catch (err) {
        throw err;
    }
};
```

Implementation of `promiseAll` that behaves similarly to `Promise.all` without using `Promise.all`:

```javascript
var promiseAll = async function(functions) {
    return new Promise((resolve, reject) => {
        let count = 0;
        const results = new Array(functions.length);

        if (functions.length === 0) {
            resolve(results);
            return;
        }

        for (let i = 0; i < functions.length; i++) {
            let fn = functions[i];
            
            fn()
                .then(val => {
                    results[i] = val;
                    count++;

                    if (count === functions.length) {
                        resolve(results);
                    }
                })
               .catch((err)=>{
                    reject(err)
                })
        }
    });
};
```

This implementation of `promiseAll` creates and returns a new promise that behaves similarly to `Promise.all`. It sequentially processes the input array of functions and collects their results. It also efficiently handles promise rejections, making sure to reject the main promise if any of the functions fails.

Please note that while this implementation mimics the behavior of `Promise.all`, it doesn't have all the optimizations and features of the native `Promise.all` method, which is highly optimized and widely used in production environments. This custom implementation serves as a demonstration of how you can achieve similar functionality without directly using `Promise.all`.

### 15. [Is Object Empty](https://leetcode.com/problems/is-object-empty/)

```javascript

var isEmpty = function(obj) {
    for (const _ in obj) return false;
    return true
};

```

### 16. [Chunk Array](https://leetcode.com/problems/chunk-array/)

```javascript

var chunk = function(arr, size) {
    let chunkedArr = [];
    let index = 0;

    while(index < arr.length){
        chunkedArr.push(arr.slice(index, index+size));
        index+=size;
    }
    return chunkedArr;
};

```

### 17. [Array Prototype Last](https://leetcode.com/problems/array-prototype-last/)

```javascript
Array.prototype.last = function() {
  return this.length===0? -1 : this[this.length - 1];
};
```

### 18. [Group By](https://leetcode.com/problems/group-by/)

```javascript
Array.prototype.groupBy = function(fn) {
    return this.reduce((result, item) => {
        const key = fn(item);
        
        if (!result[key]) {
            result[key] = [];
        }
        
        result[key].push(item);
        
        return result;
    }, {});
};

```

### 19. [Sort By](https://leetcode.com/problems/sort-by/)

```javascript
function customSort(arr, fn) {
    const sortedArr = [...arr];  // Create a copy of the original array
    sortedArr.sort((a, b) => fn(a) - fn(b));  // Sort the copy based on fn output
    return sortedArr;
}

```

### 20. [Join Two Arrays by ID](https://leetcode.com/problems/join-two-arrays-by-id/)

```javascript
function mergeArrays(arr1, arr2) {
    const idSet = new Set(); // To store unique ids
    const resultMap = {};    // To store merged objects based on ids

    // Process arr1
    for (const obj of arr1) {
        const id = obj.id;
        idSet.add(id);
        resultMap[id] = { ...obj };
    }

    // Process arr2 and merge with arr1 if necessary
    for (const obj of arr2) {
        const id = obj.id;
        idSet.add(id);
        if (resultMap[id]) {
            resultMap[id] = { ...resultMap[id], ...obj };
        } else {
            resultMap[id] = { ...obj };
        }
    }

    // Convert resultMap to array and sort by id
    const joinedArray = Object.values(resultMap).sort((a, b) => a.id - b.id);

    return joinedArray;
}

```
### 21. Find duplicates in an array

```jsx

function findDuplicates(arr) {
  const duplicates = {};
  const result = [];

  for (const item of arr) {
    if (duplicates[item] === undefined) {
      duplicates[item] = 1;
    } else if (duplicates[item] === 1) {
      result.push(item);
      duplicates[item]++;
    }
  }

  return result;
}

const myArray = [1, 2, 3, 2, 4, 5, 4, 6];
const duplicateValues = findDuplicates(myArray);

console.log(duplicateValues); // Output: [2, 4]



```
