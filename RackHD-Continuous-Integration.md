## Goal

To provide a comprehensive, internal business quality-gate, Continuous Integration and regression test system for the RackHD open source project.

## Constraints
Anything we gate the RackHD open source project on needs to be accessible/visible to external contributors.

## RackHD targets
 - on-core
 - on-http
 - on-taskgraph
 - on-tasks
 - on-syslog
 - on-tftp
 - on-dhcp-proxy

## Pull Request Quality Gates 

The following PR quality-gate checks are required to run without error prior to request being committed to the master branch.

##### Environment

 - Supported build platform (Ubuntu 14.04).
 - Automation framework (Jenkins, Travis-CI)
 - Quality management system (SonarQube)
 - Virtual stack (ESXi, vBMC, vPDU, vSwitch)

##### Packaging Test

This step verifies each target can be built and packaged.
 - Component can be built without error (npm install, packaging, compile, etc.) with all dependencies. 
 - Package output can be installed w/o error on selected targeted platform (i.e. Ubuntu 14.04).
 - On error results shall show:
    - Test failure with error description and details
 - PR shall be gated on packaging test failure:
    - Publish comment back to PR with "-1" and error details.

##### Code Style Check 

This step executes linter and lexical checks to verify code style compliance.
 - Execution of style checks tests suite for JavaScript.
    - Currently using houndci (jshint).
    - Consider future migration to SonarQ's linter/lexer style checker and post back using Sonar's github plugin. 

##### Unit-Test

This step runs through developed software unit-tests, isolating and evaluating each codes logic and expected input/output behavior. 
 - Execution of software unit-tests for each targeted component.
 - Publish link of results with determinable results.  
 - Results shall show:
    - On failure: test failure with error description and details.
    - Duration of each unit-test executed.
    - Code coverage of each test executed.
 - PR shall be gated on unit-test failure:
    - Publish comment back to PR with "-1" and error details.
    - Notify PR author via email (directly or through github).
 - Publish results back to Sonar (notify internal PR author)

##### Functional Smoke-Test

This step executes a subset of functional tests following packaging and unit-test stages.  The main purpose of this step is to ensure the core functionality has not been impacted by requested code change. Typically smoke-tests run under with a constrained duration (i.e. no more than 30 minutes of functional tests per PR).
 - Output of each targets packaged content can be installed without error.
 - Program successfully started without error(s).
   - Selection of internal core API execution w/o error.
     - Service(s) start/stop cleanly.
     - Generates expected log output.
     - Accepts external API request w/o error.
   - Selection of external core API execution w/o error.
     - Network response (successful PXE boot, HTTP API call)
     - Invoke task (OBM service, discovery).
     - Verify DB data (lookup, deep catalog data, basic data model).
     - Messaging service (publish/receive AMQP message)
 - Results shall show:
   - On failure: test failure with error description and details
   - Duration of each functional test executed.
 - PR shall be gated on smoke-test failure:
   - Publish comment back to PR with "-1" and error details (report and log).
   - Notify PR author via email (directly or through github).
 - Publish results back to Sonar (notify internal PR author)

## Integration Test

Integration testing covers all quality gate steps plus additional developed and maintained functional tests available outside of the smoke test step.  CI should be executed continuously regardless of pending pull-requests or commit merges; once a CI cycle completes another begins.  

The goal of CI is to build confidence in the master branch code base quality, ensuring a fully functional state and able to be deployed at anytime.

##### System Level Integration

This level of testing covers end-to-end functionality through the integration of all external dependencies at the system level. The testing framework externally drives input exercising all integrated functional components and evaluates the expected output response.
 - Targets all RackHD components including their dependencies such as rabbitmq and MongoDB.  
 - Targets manageable node dependencies such as enclosures, compute nodes, PDU's, and switches that are accessible to the RackHD system.  These dependencies can be a mix of virtual and physical hardware or be a complete virtual rack.  The virtual rack approach provides more deterministic behavior, with integrated controls and prevents physical hardware resource constraints.
 - Targets end-to-end functionality controlled via external test framework (considering Python proboscis). 

##### Isolated Integration

This enables a psuedo style integration test that exercises RackHD components in isolation against their external services such as rabbitmq or MongoDB.  This test level targets development environments and external CI platforms such as Travis-CI that cannot access external nodes.  Input/Output is driven using unit-test style mock frameworks.

## Regression Test

Regression test step is a less frequent but more comprehensive test stage that is built and executed in a way to identify product regressions.  Regression test extends the CI functional test suite to broader platform and hardware requirements.
 - All SKU specific functional checks.
 - All out-of-the-box taskgraph declarations and job execution checks.
 - All out-of-band management component functional checks (switch, pdu, enclosure).

## Deployment
 - Provide a reproducible test setup that mimics the RackHD internal CI system and smoke test environment.
 - The deployment of the functional test suite shall expand on the RackHD example environment (https://github.com/RackHD/RackHD/tree/master/example) but include the necessary CI test setup files.  
 - The expectation for functional testing is to include virtual compute nodes such as vBMC Vagrant images to enable OOB management support.
