## Tests

`@Test` remains the same. However instead of `org.junit.Test` you now use:

`org.junit.jupiter.api.Test`

## Assertions

Update the import to 
`org.junit.jupiter.api.Assertions`

**Note** for any assertions with error messages, the message is moved as the second argument.

For example:
```java
# JUnit 4
assertTrue("No messages returned", messages != null && messages.size() > 0);

#Junit 5
assertTrue(messages != null && messages.size() > 0, "No messages returned");
```

## Before

Import: `import org.junit.jupiter.api.BeforeEach`

Replace `@Before` with `@BeforeEach`

## BeforeClass

Import: `import org.junit.jupiter.api.BeforeAll`

Replace `@BeforeClass` with `@BeforeAll`

## After

Import: `import org.junit.jupiter.api.AfterEach`

Replace `@After` with `@AfterEach`

## AfterClass

Import: `import org.junit.jupiter.api.AfterAll`

Replace `@AfterClass` with `@AfterAll`

## Category

Remove `@Category` because JUnit 5 doesn't support categories like JUnit 4. Instead, it uses tags (`@Tag`), which you can adapt based on your requirements.

Import `@Tag` like so:
`import org.junit.jupiter.api.Tag;`

Then use `@Tag` as follows:

For example: `@Category(AsyncLoggers.class)` is replaced with `@Tag("AsyncLoggers")`

## RunWith

Add imports:

`import org.mockito.junit.jupiter.MockitoExtension;`

`import org.junit.jupiter.api.extension.ExtendWith;`

Replace `@RunWith(MockitoJUnitRunner.class)` with `@ExtendWith(MockitoExtension.class)`

## ClassRule
`@ClassRule` is [deprecated in Junit5](https://junit.org/junit5/docs/current/user-guide/#migrating-from-junit4-tips) and, unfortunately, the translation is not _straight forward_. It depends on the implementation. At the moment we have successfully migrated one of is usages in [this PR](https://github.com/neighbourhoodie/logging-log4j2/pull/2/files#diff-1efa97fc331dca7181bac5e18d3928d62996e2785969e1ac2a9c32a2227e7c0c)

I'll explain this example:
- Now the class has a new decorator `@LoggerContextSource`, to which we pass the value of the config file (`value = "log4j2-jdbc-dbcp2.xml"`) and the `timeout` (the timeout value is from `LoggerContextRule.createShutdownTimeoutLoggerContextRule`)
- In the test function, we no longer need to get the appender as it is provided as a parameter of the function.

Please update this section when they request changes for the PR we'll do in their side, to reflect the end result they are looking for.

