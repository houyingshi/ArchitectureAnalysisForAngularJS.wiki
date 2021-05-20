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
