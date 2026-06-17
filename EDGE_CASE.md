# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified:
   - **Invalid Mark Range**: The system should ensure that a student's mark is always within a valid range (0 to 100 inclusive).

2) How you have accounted for this in your implementation:
   - In both the `POST /students` and `PUT /students/<id>` endpoints, I added a validation check.
   - If the provided `mark` is less than 0 or greater than 100, the server returns a 404 error (as per the requirement to use 404 for simplicity) instead of persisting the invalid data to the database.
