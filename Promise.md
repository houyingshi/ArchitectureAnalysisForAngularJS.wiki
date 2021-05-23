Promise是一种封装和组合未来值的易于复用的机制。

promise代表的底层值的可用时间可能是现在或将来，但不管怎样，promise归一保证了行为的一致性。我们可以按照不依赖于时间的方式追踪值X和Y。它们是未来值。

等待未来值X和Y的逻辑隐藏在了add(..)内部,add通过all创建了一个等待xp、yp就绪的promise，然后then又创建了一个计算相加和的promise。

在执行过程中，不管是add里边的哪个promise发生了错误，最终都会触发最终的错误处理函数。

promise本身屏蔽了数据的时间特性，在代码的层次上保证了promise顺序执行。

从时间的角度来看，promise只有两种状态，数据未就绪和数据已就绪状态，数据就绪又分为数据正常和数据异常两种情况；promise数据就绪之后就保持此状态不会发生变化。
其实也可以从概率的角度来考虑，可以有一个概率来衡量未来数据就绪的可能性，但是一旦这个事件发生了，概率对这个已经发生的确定的结果也就没有意义了；

promise作为中间者
1. 调用方持有promise来决定是否响应数据处理事件，避免了直接使用回调将控制权拱手让给被调用方，实现了控制的反转；
2. promise作为独立的对象实例，避免了调用方和被调用方的依赖耦合，任何人只要持有promise都可以自由的决定自己是否关注对应的事件；

```
<script>
    function add(xp, yp){
        return Promise.all([xp, yp])
        .then(function(values){
            return values[0] + values[1];
        });
    }

    add(fetchX(), fetchY())
    .then(function(sum){
        console.log(sum);
    }, function(err){
        console.log(err);
    });

</script>
```

可以使用鸭子类型来检测返回的实例是否是Promise，但是这并不是完美的方案，他会将所有具有then的对象认为是Promise。

```
    var t = {then:function(){}};

    var obj = Object.create(t);
    if('then' in obj){
        console.log("then exists in obj");
    }

    Object.prototype.then = function(){};

    var strObj = {};
    var arrObj = [];
    if('then' in strObj){
        console.log("then exists in strObj");
    }
    if('then' in arrObj){
        console.log("then exists in arrObj");
    }

    // then exists in obj
    // then exists in strObj
    // then exists in arrObj
```
虽然Promise本身并不是异步的，但是其可以保证执行的异步特征，对于线性执行的使用立即值进行表决的情况，虽然其在初始化Promise的时候直接执行，但是其可以保证then的回调函数执行的异步性。

Promise只能保证本身根据then回调函数注册的顺序执行，对于多个Promise，由于每个Promise表决时刻的不确定性，所以我们无法强求它们之间的任何的执行顺序。
```
    function multiPromise(){       

        let p1 = new Promise(function(resolve){
            console.log('enter p1 promise');
            resolve(new Promise(function(resolve){
                console.log('enter p1 inner promise');
                resolve(1);
            }));
        });

        p1.then(function(){
            console.log('p1 finish');
        })

        let p2 = new Promise(function(resolve){
            console.log('enter p2 promise');
            // resolve(new Promise(function(resolve){
            //     console.log('enter p2 inner promise');
            //     resolve(2)
            // }));
            resolve(2);  
            
        });

        

        p2.then(function(){
            console.log('p2 finish');
        });
    }

    multiPromise();
    // enter p1 promise
    // enter p1 inner promise
    // enter p2 promise
    // p2 finish
    // p1 finish
```
Promise是对未来数据的承诺，则其表决的时间是位置的，Promise除了要保证正常情况下对then回调的执行，而且也会保证各种异常情况下对then回调的执行。

```
function cancelPromise(delay){
    return new Promise(function(resolve, reject){
        setTimeout(() => {
            reject('promise is timeout.');
        }, delay);
    });
}  

function longTimeTask(){
    return new Promise(function(resolve){
        setTimeout(() => {           
            resolve(1);
        }, 4000);
    });
}

Promise.race([longTimeTask(), cancelPromise(2000)]).then(function(data){
    console.log('long time task finished.');
},function(err){
    console.log('long time task is cancled.');
});

// long time task is cancled.
```

Promise表征的是异步数据从无到有的一个过程，它需要保证只能有一次决议，从这里可以看到表决使用的resolve必然持有或者可以访问对应的Promise的状态，以便其可以知道Promise的表决状态；

```
function promiseStatus() {
    let p1 = Promise.resolve(1);
    console.log(p1);
    p2 = p1.then(function (data) {
        console.log(data);
        return data * 2;
    });
    console.log(p2);

    let p3 = p2.then(function (data) {
        console.log(data);
        console.log(p2);
    });
}

promiseStatus();

// Promise {<fulfilled>: 1}
// 	__proto__: Promise
// 	[[PromiseState]]: "fulfilled"
// 	[[PromiseResult]]: 1
	
// Promise {<pending>}
// 	__proto__: Promise
// 	[[PromiseState]]: "pending"
// 	[[PromiseResult]]: undefined
	
// 1
// 2

// Promise {<fulfilled>: 2}
// 	__proto__: Promise
// 	[[PromiseState]]: "fulfilled"
// 	[[PromiseResult]]: 2
```
Promise会捕获在决议过程中或者then处理过程中发生的任何异常，并作为拒绝来处理。

```function exceprionPromise(){
    let p = new Promise(function(resolve){
        exceptionFuncInPromise();
        resolve(1);
    });

    var p1 = p.then(function(data){
            console.log('promise execute sucessful');
        },function(err){
            console.log('promise execute error, exception is ' + err);
            exceptionFuncInThen();
    });

    p1.then(function(data){
        console.log('then execute sucessful');
    }, function(err){
        console.log('then execute error, exception is ' + err);
    });
}

// exceprionPromise();

// promise execute error, exception is ReferenceError: exceptionFuncInPromise is not defined
// promise.html:185 then execute error, exception is ReferenceError: exceptionFuncInThen is not defined
```
