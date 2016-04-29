# Dell BIOS settings get/set tasks

## Background

RACADM support enables us to dig into the details of the BIOS settings, and one of the most commonly sought after features is verifying that VT-x is enabled on the relevant machinery, or explicitly setting it on. This proposal would extend the tasks to include specific Dell platform tasks to verify the value of VT-x (enabled or off) and to toggle it on or off.

## Goals/Success Criteria

 - Workflow task defined to retrieve VT-x settings from Dell hardware via their SKU packs and capture that data into a new catalog source
 - Workflow task added to discovery when Dell hardware is identified
 - Updating order of Discovery flows to allow for SKU specific tasks after SKU identification
 - Workflow task(s) to set VTx BIOS setting either on or off, and updating the catalog for the node when it's complete
 - Supported hardware to include:
   - SKU pack for c6320
   - SKU pack for R630
   - SKU pack for R730
   - SKU pack for R730XD

## API
