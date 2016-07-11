# Topic Backlog
- Discuss potential Swagger vulnerability: [CVE-2016-5641] (https://community.rapid7.com/community/infosec/blog/2016/06/23/r7-2016-06-remote-code-execution-via-swagger-parameter-injection-cve-2016-5641)
- Password redaction and encryption.
- any opinions or guidance on anything else in the “unscheduled” work items bucket or other efforts/features that aren’t listed there that you think would add a significant value proposition to RackHD.

# Meeting notes
- [4/6/2016] (https://groups.google.com/forum/#!topic/rackhd/pbTgDlMEH1Qs)
- [4/13/2016] (https://groups.google.com/forum/#!topic/rackhd/uxCVAkK2hT0)
- [4/20/2016] (https://groups.google.com/forum/#!topic/rackhd/YoHLeGa91uc)
- [4/28/2016] (https://groups.google.com/forum/#!topic/rackhd/YQrLbpmKJrY)
- [5/12/2016] (https://groups.google.com/forum/#!topic/rackhd/9BmA4Bvfg20)
- [6/1/2016] (https://groups.google.com/forum/#!topic/rackhd/kXVSHrCdoX8)
- [6/15/2016] (https://groups.google.com/forum/#!topic/rackhd/ilrGFL98krk)
- [6/28/2016] (https://groups.google.com/forum/#!topic/rackhd/rK9z8lpgwKE)

# Upcoming agenda items

## Next Meeting 7/13/2016

Specs to review/discuss:
- https://github.com/RackHD/RackHD/wiki/%28optional-configurable%29-Persistence-Layers-for-RackHD
  - include Zack for discussion here
  - specific follow up:
    - Brian suggesting use of per-model backend storage selection, and updating testing to accomodate
    - Migration efforts - switching from MongoID to UUID in reference cases, include with OBM migration effort, and how to handle migrations like this in general in the future 

- TBD: SKU pack loading at build time

There’s a need coming up for container-build-time or
OVA-creation-time preloading of SKU packs that we don’t have a spec for yet.
Jim Turnquist was talking to me about the needs on 6/10, is on PTO week of 6/13, so it's coming, but don't know status yet of the ask/specific needs.

- https://github.com/RackHD/RackHD/wiki/proposal-centos-based-microkernel

- https://github.com/RackHD/RackHD/wiki/proposal-integration-test-expansion

There’s a lot of dancing around CI for RackHD - and it’s time to talk about the longer
vision for RackHD in regards to releases, testing, and what “stakes in the sand”
we should be considering for RackHD as an open source technology.

- redaction and secrets
  - question of where to handle from @davidjohnblodgett https://github.com/RackHD/on-http/pull/338
  - secrets from base model setup per @brianparry at https://github.com/RackHD/on-core/pull/164

- TBD: UCS Support

There’s more circling around out there that hasn’t landed in terms of specific needs,
use cases, or what needs to be accommodated. UCS compute server efforts and validation
work are most likely, but also potentially some means of integrating with and leveraging UCS Director.

- multi PR validation proposal (Alan Wei)
  - https://groups.google.com/d/msg/rackhd/9PbSIMGXJZo/1VTfV2adAwAJ

- proposal to add "state" and "obmstate" to models for nodes
  - https://groups.google.com/forum/#!topic/rackhd/EcAIRdVx42E

- task schema URI routes
  - https://groups.google.com/forum/#!topic/rackhd/_x2YOkhOloE

- unused configuration files (RackHD bug - https://github.com/RackHD/RackHD/issues/285)

- multi-PR quality gate mechanism
  - https://groups.google.com/forum/#!topic/rackhd/9PbSIMGXJZo

- docker-ized microkernel
  - https://groups.google.com/forum/#!topic/rackhd/cSYYxhtPWY0