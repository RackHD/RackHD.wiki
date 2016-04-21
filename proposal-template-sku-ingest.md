# Standardize our process for ingesting new hardware

## Background

New hardware setup for various levels of RackHD capability has been an ad-hoc process, now iterated to the point where we have some common tasks and a checklist for verifying functionality with RackHD, including discovery, OS install processes, firmware and related tooling extensions, and telemetry capture. Internally, we've been referring to these levels of functionality for compute servers as:

* tier 1 : basic discovery
* tier 2 : OS installs functionality and validated
* tier 3 : firmware or hardware specific tooling overlays (firmware update capabilities)
* tier 4 : telemetry capture

## Goals

- Standardize new hardware platform type of work to make it as straightforward as possible
  - Clearly define required feature list in tier-1/2/3/4
  - Create work template/SOP/checklist to guide what to do / how to do in each tier; Cover development and validation phase
  - Create document structure to capture datasheet/binary file/tools; Identify any dependency
- Document this process in the RackHD developer's guide (https://github.com/RackHD/docs/tree/master/docs/devguide)

## API

## Discussion
