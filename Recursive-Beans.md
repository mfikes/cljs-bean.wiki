Experimental branch implementing recursive beans: https://github.com/mfikes/cljs-bean/tree/recursive

The idea doesn't seem to interact well with the object extraction feature.

```
cljs.user=> (bean #js {:a 1, :obj #js {:x 13, :y 17}})
{:a 1, :obj #js {:x 13, :y 17}}
cljs.user=> (update *1 :obj bean)
{:a 1, :obj {:x 13, :y 17}}
cljs.user=> (object *1)
#js {:a 1, :obj {:x 13, :y 17}}
```

Another example is updating in a contained vector.