# Filter tests by name or regex

You can filter which test files you want to test.
To use this feature, you need to add ***filterByTestName*** or ***filterByRegexTestName*** in the **testOptions.json** .

## filterByTestName

It is a field that only acept an array of strings.

### Example
```bash
["hello.test.js", "random.test.js"]
```
When you start the test, it will only apply to the name tests "hello.test.js" and "random.test.js"

## filterByRegexTestName

It is a field that only acept a regex.

### Example
```regex
"^.+\\.read\\.test\\.js$"
```

When you start the test, it will only apply to name tests that match the sent regex

<br />

***Note: filterByRegexTestName and filterByTestName fields are mutually exclusive***

## Examples

### - testOptions.json with filterByTestName

