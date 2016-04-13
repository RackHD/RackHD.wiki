#CI improvements:
* Should fixes be incorporated while tests are running to observe changes in error rate?
* Probably don't need full 300 passes initially; day-long sample is probably sufficient
* Should prioritize issues we know about; no need to wait for data.
* Watch data in real-time to determine how many runs are required for a baseline (Jenkins dashboard or email digest)

#Enable auth
* Local user exception - first user needs to be created: Need documentation and possible ease of use improvements around this.
* list of default privileges need to be established for 2.0 API
* Creating multiple swagger instances is a challenge, recommend role-based southbound route access control for V2.
* Tests use their own config file so can disable auth for testing and enable for production.
* Add authentication specific testing later.
  - when authentication breaks, only these tests should fail.
* Need testing for user routes, roles, and privileges.

#Node 0.10
* Node 4 - v8 engine performance improvements: array allocation, etc.  
* ES6 improvements included in Node 4.
* Proposed deprecation of Node 0.10 as soon as possible.
  - Wait until after CI stabilization.
  - Up front documentation work can start soon (create issues in Pivotal to track parallel efforts).