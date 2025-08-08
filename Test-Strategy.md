This project uses Playwright's API testing capabilities to validate the endpoints provided by Reqres. The strategy focuses on ensuring correctness of API behavior through automated tests integrated with CI.

## Scope
* User management endpoints (GET, PUT, POST, and DELETE)
* Positive Tests: Verify that the API returns expected responses for valid inputs (e.g., successful user creation, retrieval).
* Negative Tests: Ensure the API handles invalid or unexpected inputs correctly (e.g., invalid page numbers, missing parameters).
* Schema Validation: A schema validation step can be added to confirm API responses conform to a defined structure.
* Response Time Tests: Ensure major API calls return under a certain duration.

## Out of Scope
* Performance Testing: ReqRes website noted only 100 calls per day for the version I have access to

## Test Planning
Take a look at my mind map [here](https://xmind.ai/share/9BMZlbTE) to see the the areas covered. I used a mind map to brainstorm a list of comprehensive test cases.

## Tool Selection
Playwright: Chosen for a few reasons:
* Native support of API testing and integration with modern CI pipelines. 
* The team at Keeper Security plans to use Playwright more in their UI and End-to-End automation testing. Having both type of tests (UI and API) in the same tool will help engineers reduce tool switching and context loss.
* Playwright can run API tests asynchronously, allowing for faster speeds and support for scaling. Postman, another tool in consideration, is not able to run asynchronously.
* Playwright allows me to be very clear in how I structure my reusable components (helpers, data files, and schemas), as opposed to Postman. Clarity is important for me when working with new teammates.

## Code Structure
Breakdown of major folders at the root level
  - **tests**: Contains list of test spec files. Specs are organized by major functionality (create new user, update user, get all users, get single user, and delete user)
  - **helpers**: Contains helper function for schema validation reused across spec files. 
  - **schemas**: Contains schemas used to do schema validation. We expect data to be in this format when coming from the API

## Defects
While running tests, I noticed many issues with this user management API. Here are some brief descriptions for the sake of time. I kept my tests running with failures, and did not skip them. See the full report to know all of the cases that fail.
1. When creating and updating users, users aren't persisted. This API only seems to be for quick request and response validation.
2. There isn't any validation on the API for required fields, bounds checking, data type restriction, or any detail schema validation. In many instances, the API will still return a success even if the data seems to be invalid.
3. There is no checking for ID when updating, retrieving, or deleting users. For deletion, even if the ID doesn't exist, the system will show that the deletion was successful. 

## Expected Test Results
14 passed, 2 skipped, 10 failed

