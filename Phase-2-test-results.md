| Phase   | Features                                                   | SoW Count | Real Count |
| ------- | -----------------------------------------------------------| --------- | ---------- |
| Phase 2 | IGMP Snooping - from scratch. All other - provided by MISL | 90        | 90         |
|         | Port Isolation                                             | 11        | 11         |
|         | Policer DP                                                 | 18        | 18         |
|         | IPv6                                                       | 15        | 15         |
|         | IGMP Snooping                                              | 7         | 7          |
|         | Storm Control                                              | 14        | 14         |
|         | Devlink                                                    | 25        | 25         |

**Test Run Status**

*Aldrin2, AS5114*
| Status  | 04/30 | 05/07 | 05/21 | 05/25 | 05/26 | 05/28 |
|-------- |-------|-------|-------|-------|-------|-------|
| PASS    | 134   | 122   | 183   | 186   | 189   | 191   |
| FAIL    | 24    | 49    | 12    | 11    | 8     | 6     |
| XPASS   | 1     | 0     | 0     | 0     | 0     | 0     |
| XFAIL   | 1     | 2     | 2     | 2     | 2     | 2     |
| SKIPPED | 0     | 0     | 19    | 19    | 19    | 19    |
| Report  | [Link](https://plvisiondevs.github.io/dent-test-results/2023-04-30/basic_agg1_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-07/basic_agg1_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-21/basic_agg1_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-25/basic_agg1_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-26/basic_agg1_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-28/basic_agg1_suite_group_functional.html) |

Opened issues:
* [test_igmp_snooping_modified_query fails with absent Mdb entry for port](https://github.com/dentproject/testing/issues/337)
* [Several storm_control tests fail on Aldrin2](https://github.com/dentproject/testing/issues/339)
* [test_port_isolation_interaction_route_between_vlan_devices fails due to the absence of expected traffic](https://github.com/dentproject/testing/issues/338) - [Add port_isolation_vlan_interfaces test](https://github.com/dentproject/testing/pull/344)


*AC3x, TN48M-P-DN*
| Status  | 04/30 | 05/07 | 05/21 | 05/26 | 05/28 |
|-------- |-------|-------|-------|-------|-------|
| PASS    | 144   | 137   | 202   | 203   | 203   |
| FAIL    | 14    | 34    | 10    | 11    | 11    |
| XPASS   | 1     | 0     | 0     | 0     | 0     |
| XFAIL   | 1     | 2     | 2     | 2     | 2     |
| SKIPPED | 0     | 0     | 2     | 2     | 2     |
| Report  | [Link](https://plvisiondevs.github.io/dent-test-results/2023-04-30/basic_infra2_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-07/basic_infra2_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-21/basic_infra2_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-26/basic_infra2_suite_group_functional.html) | [Link](https://plvisiondevs.github.io/dent-test-results/2023-05-28/basic_infra2_suite_group_functional.html) |

Opened issues:
* [test_igmp_snooping_modified_query fails with absent Mdb entry for port](https://github.com/dentproject/testing/issues/337)
* [Several tests fail on testbed connected to specific Ixia Card due to invalid checksum](https://github.com/dentproject/testing/issues/330)
* [test_port_isolation_interaction_route_between_vlan_devices fails due to the absence of expected traffic](https://github.com/dentproject/testing/issues/338) - [Add port_isolation_vlan_interfaces test](https://github.com/dentproject/testing/pull/344)
* [Devlink single block test fails with invalid CPU trap rate](https://github.com/dentproject/testing/issues/343) - [Regression fixes](https://github.com/dentproject/testing/pull/340)