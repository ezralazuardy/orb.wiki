![Orb Lifecycle](https://raw.githubusercontent.com/ezralazuardy/orb/master/images/orb-lifecycle.png)

## Listening to Orb Lifecycle

You can use the OrbListener interface to implement a callback when Orb lifecycle method is called.

To apply the listener, you can use  ```setListener()``` method.

You can implement an OrbListener to you current Activity or Fragment, and set 'this' as parameter to ```setListener()``` method.

```kotlin
class MainActivity : AppCompatActivity(), OrbListener {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        Orb.with(this).setListener(this).observe {
            // do something awesome..
        }
    }

    // here you should override the OrbListener method
}
```

or, you can apply the OrbListener directly by create it's new instance :

```kotlin
Orb.with(this).setListener(object : OrbListener {
    // here you should override the OrbListener method
}).observe {
    // do something awesome..
}
```

**Note**: If you've set a listener to Orb, and then you set another listener to it, Orb will overwrite the old listener.

```kotlin
val listener1 = object : OrbListener {
    // override the OrbListener method
}

val listener2 = object : OrbListener {
    // override the OrbListener method
}

val orb = Orb.with(this).setListener(listener1)
orb.setListener(listener2) // overwrite the old listener, applying the listener2
```

## The OrbListener
OrbListener have several method to be overriden if you've implement it in your Activity or Fragment class.

Here's the OrbListener's method : 

| Method Name     | Information                                      |
| --------------- | ------------------------------------------------ |
| onOrbObserve()  | Called after client code calls .observe()        |
| onOrbActive()   | Called when activity lifecycle calls .onResume() |
| onOrbInactive() | Called when activity lifecycle calls .onPause()  |
| onOrbStop()     | Called after client code calls .stop()           |