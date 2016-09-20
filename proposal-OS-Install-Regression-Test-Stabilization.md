# OS Install Regression Test Stabilization

- (ORFS-XXX)

## Background

This proposal is being created for the efforts required to stabilize the nightly automated regression testing covering RackHD OS Installation Workflows (reference: http://rackhdci.lss.emc.com/job/Continuous-Test/job/OS-Install-Jobs/).  This nightly regression testing is performed via Jenkins jobs that execute the OS Installation Workflows for ESXi 5.5, ESXi 6.0, CentOS 7.0, CentOS 6.5, OpenSUSE 42.1, Ubuntu 14.04, Windows Server 2012, and in the very near term, CoreOS.  Stabilization and improvements to this testing will be made so that issues in this primary RackHD feature can be caught sooner than later.

## Goals
- Put the Jenkins slave 05 node back in to a functioning state (this is the node responsible for OS regression tests).  
- Expand tests to include both min and max payload.  Testing with max payload also implies network devices will be setup (static IPs will be tested).
- Update the tests to use the payload in RackHD Samples.  This ensures the documented Samples are functioning as expected.  

## Success Criteria

- Nightly regression testing is performed via Jenkins jobs executing the OS Installation Workflows for ESXi 5.5, ESXi 6.0, CentOS 7.0, CentOS 6.5, OpenSUSE 42.1, Ubuntu 14.04, Windows Server 2012, and CoreOS.
  - The regression test for each OS is expanded to include both min and max payload.
  - The regression test for each OS is modified to use the payload in RackHD Samples.
- Results are reported to the dashboard: http://rackhdci.lss.emc.com/job/Continuous-Test/job/OS-Install-Jobs/
- One full week of stable testing for all OSs is performed, excluding any issues that are introduced as real errors (proving this regression test suite is working!).


## Current Known Issues

- The daily Jenkins OS installer jobs are currently failing (https://github.com/RackHD/RackHD/issues/414)
- The Jenkins jobs haven't been cleaning up correctly on failure or exit and port 9090 never closes.  This caused new instances of vagrant to fail building and running.  Maglev-BRI team is aware as part of the functional testing efforts.  Will need to see if there is a tracking story/github issue for this work and if the fix for the Functional testing efforts will resolve this Regression test issue.
