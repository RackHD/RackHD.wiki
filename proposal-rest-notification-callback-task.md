# rest notification callback task

## Background

Benno has been leveraging the basic REST Task to make callouts to his other systems to tie into specific step points in his workflows. There’s a new south-bound API for notifications that Maglev just implemented, and one of the mechanisms that Benno would like to take advantage of is allowing scripts or processes running on his nodes to “call back” and report success/failure into the workflow so that information can be propagated upward, including failure case information (block of text with the reason, etc).

Benno also wanted to leverage this same kind of mechanism to simply report progress of the workflow that had been invoked, to make it easier to “see what was happening” in the process of very long workflows. I think some of the Maglev team had this same brainstorm a while back when they were working on secure erase as a means to provide “progress information on the state” of a specific task in a workflow.

## Goals

* RackHD to provide a southbound hook for other systems to POST information into RackHD. 

## Success Criteria

* Verify outside system is able to post messages to RackHD via the call-back soutbound API.

## Dependency

internal reference: [[ORFS-312|https://hwjiraprd01.corp.emc.com/browse/ORFS-312]]

## API

## Discussion
