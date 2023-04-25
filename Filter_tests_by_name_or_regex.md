# Filter tests by name or regex

You can filter which test files you want to test.
To use this feature, you need to add ***filterByTestName*** or ***filterByRegexTestName*** in the **testOptions.json** .

## filterByTestName

It is a field that only acept an array of strings.

This field can go in the root of testOptions.json or in the
virtualUserSuites objects. Also you can defined it in your .env file as 
FILTERED_FILES

![image](https://user-images.githubusercontent.com/66818290/229244801-0e5efa3c-6da0-4b6d-8d6e-935ef12c15fb.png)

![image](https://user-images.githubusercontent.com/66818290/229244844-31ed3943-728d-447a-9928-39701e1fef67.png)

![image](https://user-images.githubusercontent.com/66818290/229245375-6ae676d1-011e-4e06-a163-c9b15c0b8c5c.png)


### Example
```bash
["hello.test.js", "random.test.js"]
```
When you start the test, it will only apply to the name tests "hello.test.js" and "random.test.js"

## filterByRegexTestName

It is a field that only acept a regex.

This field can go in the root of testOptions.json or in the  
virtualUserSuites objects. Also you can defined it in your .env file as 
FILTER_BY_REGEX_TEST_NAME

![image](https://user-images.githubusercontent.com/66818290/229245808-e983995f-8e71-43b6-8ceb-6d1f9a0163ca.png)

![image](https://user-images.githubusercontent.com/66818290/229245756-6377efe0-d8c3-4144-8a44-cd166e221e8d.png)

![image](https://user-images.githubusercontent.com/66818290/229251251-2406c76f-a566-40d4-8c69-1c346b003f89.png)


### Example
```regex
"^.+\\.read\\.test\\.js$"
```

When you start the test, it will only apply to name tests that match the sent regex

<br />

***Note: filterByRegexTestName and filterByTestName fields are mutually exclusive, if you try to put both , there will be an error***


