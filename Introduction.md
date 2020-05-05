## What is Orb?
As explained in the [README](https://github.com/ezralazuardy/orb/blob/master/README.md) section of this repository, Orb is a lifecycle-aware asynchronous network monitoring library to simplify the needs of network state monitoring in Android.

The main point is that Orb can be used to monitor / observe the device network state and type. It's work asynchronously so that you won't get a hang or stuttering effect on the device. Orb is also lifecycle-aware. You don't need to worry about memory leak, all already handled by Orb. You just need to focus on functionality of your app, and let Orb do all the network monitoring stuff.

## How Orb works
Orb is an implementation of Android Live Data that use an observable pattern to get the network state data in realtime. This is what makes Orb lifecycle-aware. Since the lifecycle of Live Data object is already handled automatically by Android lifecycle, you don't need to handle the Orb lifecycle manually. It's guarantee you to be flexible and no memory leak. You can just start Orb and forget about it, it'll handle the lifecycle based on your Activity lifecycle automatically. The Orb lifecycle is already explaned in the wiki.

How Orb determine the current network state and type is by using ConnectivityManager. And due to some Android ConnectivityManager API deprecation, applying network managing algorithm can be a little bit hard and tricky. Here's come Orb to the rescue. Orb is simple, powerful, sweet, and the most important, idiomatic!. It's written in pure Kotlin.

## Why Orb?
To be honest, you can create your own code to handle with Android Networking stuff by using Connectivity Manager. But, please consider some point of these :
1. Orb can help you deal with Connectivity Manager API deprecation.
2. Orb works asynchronously with lifecycle-aware feature.
3. Orb API designed to be simple, idiomatic, but still considering the performance and flexibility.
4. Orb is free and ready to use.

So, why not give it a try?