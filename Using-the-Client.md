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