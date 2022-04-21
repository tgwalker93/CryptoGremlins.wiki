We build our tests using the jest framework. The test suite can be executed with (which is configured in our GitHub Actions):
```
npm run test
```
# Unit Tests
[crypto-list.test.js](https://github.com/tgwalker93/CryptoGremlins/tree/main/client/src/pages/crypto-list) - This is a unit test to make sure that the React component properly renders. This test is currently passing.

[crypto-profile.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/client/src/pages/crypto-profile/crypto-profile.test.js) - This is a unit test to make sure the React component properly renders and that the button with "Back To Crypto Listings Page?" is active because if it weren't that would mean there were no results to display, meaning our database was either empty or didn't get the data correctly.
This test is currently passing.

[landing-page.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/client/src/pages/landing-page/landing-page.test.js) - This is a unit test to make sure the React component properly renders. This test is currently passing.

[request.test](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_collector/test/request.test.js) - This test file is for unit tests in our data collector. Currently, we have one unit test that tests that the first crypto is Bitcoin, and one unit test to check that the second crypto is Ethereum (because these are the 2 crypto projects with the highest market cap). This test is currently passing.



# Integration Tests
[data-analyzer.test.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_analyzer/test/data-analyzer.test.js) - This is an integration test that uses mocks and a spy, which tests the following:
1) Comments are accurately saved into the database (mock database connection)
2) The data analyzer properly handles comments of improper format such as comments which only include digits in the text
3) The data analyzer properly identifies the "trending" coins based off number of recent reviews

This test is currently passing.


# Acceptance Tests
User: Dana Peterson (Teacher at Manhattan Middle School, Boulder, CO)

|User Story| User Acceptance|
|:---|:---:|
|[As a user I want to see a working website that is stable and fast](https://www.pivotaltracker.com/story/show/181731320)|<ul><li>- [x] </li></ul>|
|[User wants to enter in information on website](https://www.pivotaltracker.com/story/show/181737325)|<ul><li>- [x] </li></ul>|
|[User wants to view data](https://www.pivotaltracker.com/story/show/181737385)|<ul><li>- [x] </li></ul>|
|[User able to view spam detection](https://www.pivotaltracker.com/story/show/181577735)|<ul><li>- [x] </li></ul>|
|[User able to view list of coins on landing page](https://www.pivotaltracker.com/story/show/181532678)|<ul><li>- [x] </li></ul>|
|[User able to navigate to page specifically for crypto project that they click on](https://www.pivotaltracker.com/story/show/181577562)|<ul><li>- [x] </li></ul>|
|[User able to leave a comment for a specific coin](https://www.pivotaltracker.com/story/show/181577587)|<ul><li>- [x] </li></ul>|
|[User sees crypto projects sorted by market cap on main page by default](https://www.pivotaltracker.com/story/show/181890300)|<ul><li>- [x] </li></ul>|
|[User wants to know that the software works well and has been tested](https://www.pivotaltracker.com/story/show/181731283)|<ul><li>- [x] </li></ul>|
|[User wants to know if the website is up and healthy](https://www.pivotaltracker.com/story/show/181905576)|<ul><li>- [x] </li></ul>|
|[User wants to see most trending crypto projects based on recent comments](https://www.pivotaltracker.com/story/show/181601173)|<ul><li>- [x] </li></ul>|
|[User wants to be able to rate other user's comments](https://www.pivotaltracker.com/story/show/181896269)|<ul><li>- [x] </li></ul>|
|[User wants to toggle sorting by market cap vs. number of comments](https://www.pivotaltracker.com/story/show/181601173)|<ul><li>- [x] </li></ul>|
|[User wants to be able to search for crypto project](https://www.pivotaltracker.com/story/show/181603931)|<ul><li>- [x] </li></ul>|



### User Comments
1) Would be nice to have a more colorful webpage with maybe some images
 - response: we are working to improve the UI to be more visually appealing 
2) Wish search functionality was able to handle different inputs like ticker, or misspellings
 - response: we are working to extend the functionality of our search feature
