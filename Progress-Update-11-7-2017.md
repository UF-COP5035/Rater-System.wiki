# Project Progress Update #3

## Progress in Functionality
- Backend functionality
  - API routes created using MongoDB Aggregation pipeline for CRUD operations
  - Service methods are implemented for ease of API usage

## Software Engineering Techniques
- Using Github for issue management
  - Project board broken into versions
  - Update status to keep other up to date on progress
- Code Review
  - All code must be code reviewed before being released
    - Have checks in Github to require this
- Continuous Integration
  - TravisCI for build testing (must pass before PR can be merged)
  - Travis also runs unit and e2e tests, for which all must pass as well

## State of Testing
- Both backend and frontend testing are run by `ng test`
- Coverage (`ng test --code-coverage`)
  - `64.53% Statements 191/296`
  - `58.46% Branches 38/65`
  - `34.48% Functions 40/116`
  - `61.54% Lines 168/273`
- Need to be implemented
  - End to End Testing
  - UI Testing