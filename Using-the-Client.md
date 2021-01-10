Please refer to the [Javadoc Documentation](https://niklas2810.github.io/healthchecksio-java/apidocs/com/niklasarndt/healthchecksio/HealthchecksClient.html) for details regarding methods and behavior!

## Creating a Client

```java
//Creates a new healthchecks.io pinging client for the specified UUID
HealthchecksClient client = Healthchecks.forUuid("<uuid>"); 
```

You can use a custom host as well:

```java
HealthchecksClient client = Healthchecks.forUuid("healthchecks.example.com", "<uuid>");
```

## Sending Events

```java
client.start(); //The job has just begun
client.success(); //The job was completed successfully
client.fail(); //The job failed unexpectedly
client.exitCode(5); //The job exited with a specific exit code. Non-Zero exit codes will trigger alerts.
```

## Attaching messages

```java
client.fail("Could not execute the job: " + reason); //Sends this string to healthchecks.io, which will be visible on the dashboard
```

## Checking the response

The Client will respond with a [OkHttp Response](https://javadoc.io/doc/com.squareup.okhttp3/okhttp/3.14.9/okhttp3/Response.html).
You can use this to check whether the ping was received:

```java
boolean received = client.success().get().isSuccessful​();
```

You can read the response from healthchecks.io as well:

```java
String message = client.success().get().body().string();
```

For details on what healthchecks.io will respond with, please
refer to the [Pinging API](https://healthchecks.io/docs/http_api/) docs.

## (A)synchronous execution

By default, all methods of the library are executed **asynchronously** (e.g. when calling `client.success()`). You may have already noticed that when reading the Javadocs, but most of the methods will return a `CompleteableFuture` object. Down below, you will find examples for asynchronous/synchronous execution and their up- and downsides.


**Asynchronous execution:**

As already mentioned, the library is _async by default_. That's useful *if you don't want the library to block your application workflow*, so you can execute code while the success/fail signal is sent to healthchecks.io.

Example: 

```java
CompleteableFuture<Response> response = client.success()

// Do some stuff

if(response.get().isSuccessful()) { //Check back later

}
```

Please note as well that when calling `get()` on a CompleteableFuture object, this method call will block the current thread until the response was received. Optionally, you can provide a maximum timeout for the `get()` method as well. If an error occurs, the `get()` method will throw this one a well, so you might want to either wrap the call in a try/catch statement or add a `throws` statement in your method header.

**Synchronous execution:**

In some cases, you might want to **block the current thread until the request has been completed**. "But why?", you might ask. Well let's have a look:

**⚠️ Bad example: ⚠️**

```java
client.start();
// Do some fast (!) stuff
client.success();
```

When having a look at this code, you might think that everything should work just fine. First off, we notify healthchecks.io about the start of our job. Then, we execute our actual code - it's not much and takes a very short amount of time (<5ms) to complete. Then, we will tell healthchecks that our job has been completed successfully. So, what's the deal? **You have no certainty that `start()` is actually sent before `success()`.** They are sent nearly simultaneously, and in some cases their order might be switched. Here's a proof that such stuff actually happens: 

![Order example](https://i.imgur.com/2Q9aWuI.png)

The start ping was received at `.249`, but the success signal was already there at `.248`. This actually happened to me in my [aws-s3-watchdog](https://github.com/niklas2810/aws-s3-watchdog) project and has already been fixed. Well that was really bad luck, let's have a look how to do it properly:


**Good example:**

```java

client.start().get();
// Do some fast (!) stuff
client.success().get();
```

As already mentioned, the `get()` call forces the library to wait until the response has been received.

**When you actually want synchronous execution:**

- The interval between start and success is rather short (<5ms in my experience)
- You want accurate execution times (asynchronous calls will make your application appear to be some milliseconds faster than it actually is)