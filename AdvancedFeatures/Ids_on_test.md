# Recognize identifier of each test

we know that identifying each test is important, and even more so when each test is documented in detail.

## Syntax to reconized identifier in a test

[< identifier >] - < name of test >


### Example

```javaScript
test('[dfdca452f210] - Should load login form correctly', async () => {
    // to do test
})

// the identifier is dfdca452f210
```

## Add test identifiers in report

If you added the correct identifier syntax in your test and if there are any errors, the emailed report will look like this ...

![image](https://github.com/SeleniumHQ/seleniumhq.github.io/assets/66818290/4b277231-7309-44b4-8cf4-54914e5c3a23)
