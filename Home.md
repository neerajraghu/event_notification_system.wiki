**Setup and Run Instructions:**
 1. Open your terminal.
 2. Navigate to the project directory.
 3. Run the following commands:
    **a) bundle install**
    **b) rails db:create**
    **c) rails db:migrate**
    **d) rails s**

These commands will install dependencies, set up the database, and start the Rails server.

For running the test cases, use the following command:
  **bundle exec rake test**

Note: Please replace the placeholder string "YOUR_ITERABLE_API_KEY" with the
actual Iterable API key in both the controller (controllers/events_controller.rb) and the
test file (test/controllers/events_controller_test.rb).

**Over-the-Wire Mocks for Iterable.com API:**
Yes, We are implemented in the controller tests (test/controllers/events_controller_test.rb)
using WebMock.

**Decisions:**
  1. Authentication: We have used Devise for user authentication, which is a popular choice for authentication in Rails applications.
  2. HTTParty: We have used the HTTParty gem to make HTTP requests to theIterable.com API. HTTParty provides a simple interface for making HTTP requests.
  3. WebMock: We have used WebMock to mock HTTP requests in our controller tests (test/controllers/events_controller_test.rb). Mocking HTTP requests allows you to test our controller actions in isolation without relying on external services.