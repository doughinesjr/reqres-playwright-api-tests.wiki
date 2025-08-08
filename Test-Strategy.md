This project uses Playwright's API testing capabilities to validate the endpoints provided by Reqres. The strategy focuses on ensuring correctness of API behavior through automated tests integrated with CI.

## Test Types
* Positive Tests: Verify that the API returns expected responses for valid inputs (e.g., successful user creation, retrieval).
* Negative Tests: Ensure the API handles invalid or unexpected inputs correctly (e.g., invalid page numbers, missing parameters).
* Schema Validation: A schema validation step can be added to confirm API responses conform to a defined structure.
* Response Time Tests: Ensure major API calls return under a certain duration.

## Test Planning
Take a look at my mind map [here](https://xmind.ai/share/9BMZlbTE) to see the the areas covered. I used a mind map to brainstorm a list of comprehensive test cases.

Link to [Mind Map](https://xmind.ai/share/9BMZlbTE)


## Tool Selection
Playwright: Chosen for a few reasons:
* Native support of API testing and integration with modern CI pipelines. 
* The team at Keeper Security plans to use Playwright more in their UI and End-to-End automation testing. Having both type of tests (UI and API) in the same tool will help engineers reduce tool switching and context loss.
* Playwright can run API tests asynchronously, allowing for faster speeds and support for scaling. Postman, another tool in consideration, is not able to run asynchronously.
* Playwright allows me to be very clear in how I structure my reusable components (helpers, data files, and schemas), as opposed to Postman. Clarity is important for me when working with new teammates.

## Code Structure
- Breakdown of major folders at the root level
  - **tests**: Contains list of test spec files. Tests are organized by major functionality (create new user, update user, get all users, get single user, and delete user)
  - **helpers**: Contains helper function for schema validation reused across spec files. 
  - **schemas**: Contains schemas used to do schema validation. We expect data to be in this format when coming from the API

