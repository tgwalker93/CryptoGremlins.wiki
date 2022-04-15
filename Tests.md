We build our tests using the jest framework. The test suite can be executed with (which is configured in our GitHub Actions):
```
npm run test
```
# Unit Tests
[crypto-list.test.js](https://github.com/tgwalker93/CryptoGremlins/tree/main/client/src/pages/crypto-list) - This is a unit test to make sure that the React component properly renders. This test is currently passing.

[crypto-profile.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/client/src/pages/crypto-profile/crypto-profile.test.js) - This is a unit test to make sure the React component properly renders. This test is currently passing.
We are currently still developing unit tests that will check the individual components of the web page to make sure they are accurate. 

[landing-page.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/client/src/pages/landing-page/landing-page.test.js) - This is a unit test to make sure the React component properly renders. This test is currently passing.

[request.test](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_collector/test/request.test.js) - This test file is for unit tests in our data collector. Currently, we have one unit test that tests that the first crypto is Bitcoin, and one unit test to check that the second crypto is Ethereum (because these are the 2 crypto projects with the highest market cap). This test is currently passing.



# Integration Tests
[data-analyzer.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_analyzer/test/data-analyzer.test.js) - This is an integration test that tests if our data analyzer properly handles comments that have been mis-formatted or that contain illegal characters. It is still in development, and is NOT currently passing.