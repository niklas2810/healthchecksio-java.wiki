# Using the Management API

Please refer to the [Javadoc Documentation](https://niklas2810.github.io/healthchecksio-java/apidocs/com/niklasarndt/healthchecksio/HealthchecksManager.html) for details on method usage and behavior!

## Create a Manager object

```java
HealthchecksManager manager = Healthchecks.manager("<api-key>");
```

or for a custom instance:

```java
HealthchecksManager manager = Healthchecks.manager("https://healthchecks.example.com", "<api-key>");
```

`<api-key>` can either be your normal API key, unlocking all features, or your read-only key, which will
limit the functionality of the library. Whether a method requires write-access is always mentioned in the 
Javadocs of a method.

Please refer to the [documentation](https://niklas2810.github.io/healthchecksio-java/apidocs/com/niklasarndt/healthchecksio/HealthchecksManager.html) for more detailed information.

## Code Examples: Listing

You can utilize the API to retrieve various objects from the api:

```java
Check[] checks = manager.getExistingChecks().get(); //Retrieve all checks
Check[] filteredChecks = manager.getExistingChecks("cron debian").get(); //Retrieve all checks with tags "cron" and "debian"

Check check = manager.getCheckByName("Test Check").get(); //Get check named "Test Check"
final StatusFlip[] flips = manager.getFlips(check, 3600).get(); //Receive its status flips in the last hour

//Print status flips
for (StatusFlip flip : flips) 
	System.out.printf("Test Check flipped at %s to %s!\n", flip.getTimestamp().toString(),
			flip.isUp() ? "UP" : "DOWN");

// Retrieve all registered integrations (not possible with read-only key!)
final Integration[] integrations = manager.getChannels().get();

// Print all integrations which are activated for the test check
for (Integration i : integrations) {
	if(check.hasIntegration(i))
		System.out.println(i.getName() + " is activated for Test Check!");
}
```

Please note that the `.get()` method throws exceptions, as some errors may occur during the request and parsing process. It's up to you to catch & handle them!

## Catching & Handling exceptions

```java
try {
	final Integration[] channels = manager.getChannels().get();

	System.out.println(channels[0].getName());
}  catch (Exception e) {
	System.err.println("There was an error processing the request:");
	if(e.getCause() != null && e.getCause() instanceof UnauthorizedException) {
		System.err.println("We are using a read-only key :(");
	}
	e.printStackTrace();
}
```

There are some exceptions which are provided by the library, you can find the documentation [here](https://niklas2810.github.io/healthchecksio-java/apidocs/com/niklasarndt/healthchecksio/exception/package-summary.html) with a description when they are thrown. If you think that an exception was thrown with a reason, please [open an issue](https://github.com/niklas2810/healthchecksio-java/issues/new/choose).

## Code Examples: Adding, Updating and Deleting Checks

Please keep in mind that all of these features don't work with read-only access keys!

```java
Check check = manager.getCheckByName("Test Check").get(); // Retrieve an existing check


check.setDescription("This is the new description of the check"); // Edit it
manager.updateCheck(check); // Send the update to healthchecks.io

manager.deleteCheck(check); // Delete the test check

Check newCheck = new Check(); // Create an empty check


//Fill with values
newCheck.setName("New Test Check");
newCheck.setDescription("Hello, World!");
newCheck.setSchedule("0 5 */7 * *");

newCheck = manager.createCheck(newCheck).get(); // Receive valid new object from healthchecks.io
System.out.println("New Check: " + newCheck); // Print the check
```
