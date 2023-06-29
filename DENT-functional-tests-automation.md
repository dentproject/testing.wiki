This page contains the development plan and status of automated test cases for testing specified DENT platforms using DENT testing framework.

Phase | Features/Deliverables | Total | Expected by End of Jan-23 /<br>Actual (including PRs in progress) | Expected by End of Feb-23 /<br>Actual (including PRs in progress)  | Expected by End of Mar-23 /<br>Actual (including PRs in progress)
-- | -- | -- | -- | -- | --
___Phase 1___ | _Specified tests are ported from tests provided by Marvell_ | 124 | _44 / 57_ | _89 / 101_ | _128 / 128_
  | L1 | 21 | - | 5/2 | 21/21
  | Bridging | 28 | 18 / 14 | 28/27 | 28/28
  | VLAN | 21 | 16 / 13 | 21/20 | 21/21
  | IPv4   Routing | 30 | 10 / 30 | 30/30 | 30/30
  | ACL | 14 | - | 5/18 | 18/18
  | QoS | 10 | - | -/4 | 10/10
 |  |  |  | Expected by End of Apr-23 /<br>Actual (including PRs in progress) | Expected by 19th of May-23 /<br>Actual (including PRs in progress) / Not merged PRs | --
___Phase 2___ | _Specified tests are ported from tests provided by Marvell_ | 90 | _67 / 62_ | _90 / 90 / 2_ | --
  | Port Isolation | 11 | 11/9 | 11/11/1 | --
  | Policer DP | 18 | 14/16 | 18/18/0 | --
  | IPv6 | 15 | 10/4 | 15/15/1 | --
  | IGMP Snooping | 7 | 7/6 | 7/7/0 | --
  | Storm Control | 14 | 10/10 | 14/14/0 | --
  | Devlink | 25 | 15/17 | 25/25/2 | --
 |  |  |  | Expected by End of Jun-23 /<br>Actual (including PRs in progress) | Expected by End of Jul-23 /<br>Actual (including PRs in progress) / Not merged PRs | --
___Phase 3___ | _Specified tests are ported from tests provided by Marvell_ | 100 | _61 / 0_ | _100 / 0 / 0_ | --
  | ECMP | 7 | 7/7 | 7/0/0 | --
  | LACP | 3 | 3/3 | 3/0/0 | --
  | LACP Interaction | 15 | 15/16 | 15/0/0 | --
  | LLDP | 17 | 10/16 | 17/0/0 | --
  | STP/RSTP | 25 | 5/9 | 14/0/0 | --
  | HardDrop Counters | 3 | 3/3 | 3/0/0 | --
  | Table Sizes | 3 | 3/3 | 3/0/0 | --
  | ifupdown2 | 9 | 5/0 | 9/0/0 | --
  | VRRP | 18 | 10/13 | 18/0/0 | --