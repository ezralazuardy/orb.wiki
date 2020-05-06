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
Orb.with(this).setListener(object : OrbListener() {
    // here you should override the OrbListener method
}).observe {
    // do something awesome..
}
```

## Spot The OrbListener
OrbListener have several method to be overriden if you've implement it in your Activity or Fragment class.

Here's the OrbListener's method : 

| Method Name     | Information                                      |
| --------------- | ------------------------------------------------ |
| onOrbCreate()   | Called after client code calls .with()           |
| onOrbObserve()  | Called after client code calls .observe()        |
| onOrbActive()   | Called when activity lifecycle calls .onResume() |
| onOrbInactive() | Called when activity lifecycle calls .onPause()  |
| onOrbStop()     | Called after client code calls .stop()           |