# Expansion of integration testing and PR gates

## Background

I’m sure it’s no surprise to anyone external to EMC on this list that we’re running continuous integration servers to drive more and improved automated testing for our products. We have an instance of Jenkins running today that’s working against current pull requests (with a core committer’s approval for running the tests), and for the internally re-packaged version of RackHD we have a more extensive build system that has been responsible for building packages, combining those packages into an OVA, deploying that OVA, and running some level of automated testing. Those deployments have included some hardware “stacks" dedicated to that effort and development - where a “stack” is an instance of RackHD connected to one or more compute nodes, switches, and/or PDUs.

We are at the point where we want to drive more of this testing up into the open source project, including at least allocating a small sample set of hardware for hardware qualification and validation. We are the point where we are going to need to consider some additional internal coordination, and possibly external coordination, to enable this with our internal and external community leveraging RackHD. As an open source project, we want to make sure that there’s no “hidden rules” or validation efforts that we would “block” a pull request on, so all the testing that we do as a quality gate to the system should be as applicable to external contributors as to internal.

To enable that, we’re leveraging "virtual hardware” (from a project not yet open sourced), which will hopefully be cleared for public availability shortly called “InfraSim”. In addition, we’re intending to allocate at least a few machines to a physical hardware stack that can be used to validate against real hardware as well as the virtual hardware.

In setting this up, we’ll continue to utilize Jenkins to drive these tests - and for starters, I’m expecting that we’ll start with a virtual machine based deployment of RackHD (our current demonstration environment setup).

The RackHD git repository https://github.com/RackHD/on-build-config has the scripting and additional tooling that is leveraged by jenkins today to build and update an instance of RackHD for a specific pull request to validate it - today working against a purely virtual environment. We’ve recently allocated a few additional pieces of hardware to expand the pool running those pull request jobs, and we’re doing some planning for working on what the core committers identified as the most critical next task for improving our testing - getting it more deterministic. Spec at (https://github.com/RackHD/RackHD/wiki/proposal-deterministic-improvements-in-integration-tests)

Beyond this, we need to do some planning on documentation to show how to use InfraSim (when it’s available) and document our testing mechanisms that we’re using for PR gates. Primarily to make sure that the testing can be done by external contributors with their own resources as much as our own need to keep it coordinated internally. This system needs to continue to be expanded to support testing alternate deployment configurations (Docker based, for example, as well as alternate virtual configurations) as well as have a consistent means of growing a “RackHD works with…” test run that we can use to validate hardware operations for the open source project.

Our near term goals will be to measure our coverage in concrete terms of the API footprint and lines of code covered, investigate what we can do to provide more thorough, automated regression suites operating against a fully deployed and operational system, continue to drive, report, and track on benchmarks (e.g. https://github.com/RackHD/RackHD/wiki/proposal-footprint-benchmarks) as we continue to expand features and capabilities.

## Goals

- Add a minimal physical stack that can be used to run integration tests
- measure integration and regression testing against breadth of API footprint (% covered and specifics) and lines of code operated (for example, leveraging [[nyc|https://github.com/bcoe/nyc]] or [[istanbul|https://www.npmjs.com/package/istanbul]] directly).
- Update to test installation scripts as needed to accomodate testing against a physical stack, infrasim deployment, a developer-local virtualbox environment and variant configurations such as "docker" vs "VM" based deployments.
- investigate what options are available to expose running tests (with core committer approval or relevant review) on internal hardware to community members, and how to expose errors from those environments to the developer.
- Drive to consensus with core committers our testing processes and gates, document that into our online development guide, and expectations for developer interactions as we grow those environments.
- document how to set up the testing environment so that the system can be replicated by individual contributors or external vendors with only access to the open source collateral.
- identify what systems can be used or created to host tracking of ongoing development metrics related to testing such as code coverage, footprint benchmarks, and test status and propose relevant projects for future work.
- Review the RackHD Continuous Integration spec that was created at the time RackHD was open sourced (https://github.com/RackHD/RackHD/wiki/RackHD-Continuous-Integration). Several features have been completed, some remain to be supported.  Analyze what is available to date and if it should be leveraged and/or expanded upon.  Major categories to be reviewed are: 
  - Pull Request Quality Gates
    - checks are required to run without error prior to request being committed to the master branch.
  - Integration Test
    - all quality gate steps plus additional developed and maintained functional tests available outside of the smoke test step.
  - Regression Test
    - a less frequent but more comprehensive test stage that is built and executed in a way to identify product regressions.
  - Deployment


## API

## Discussion
 - https://groups.google.com/forum/#!topic/rackhd/Yvprttg2TZ4