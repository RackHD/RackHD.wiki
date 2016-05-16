For the corecommitters and mergecop Github teams (https://github.com/orgs/RackHD/teams) that have commit privileges to the repositories.

In general, the following guidelines should be followed before merging a pull request:

- Lazy consensus has been reached (http://rackhd.readthedocs.io/en/latest/devguide/contributing.html)
- All checks are passing 
    - In some cases, exceptions need to be made based on best judgement. If two PRs are dependent on one another to pass quality gates, a CC/mergecop should verify that integration and unit tests are passing locally.
- The relevant repositories, or dependent repositories (for example, on-core) currently have a green status for unit and smoke tests on Travis/Jenkins.

- Some general rules of thumb to follow:
    - Don't merge a giant PR on a Friday afternoon :)