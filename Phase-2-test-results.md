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
| Status  | Count |
|-------- |-------|
| PASS    | 183   |
| FAIL    | 12    |
| XPASS   | 0     |
| XFAIL   | 2     |
| SKIPPED | 19    |

[Pytest report](https://github.com/plvisiondevs/dent-test-results/blob/main/2023-05-21/2305220302_basic_agg1_suite_group_functional.html)

Fails:
* Phase 1:
  * Bridging: 4
* Phase 2:
  * IGMP: 1 - [test_igmp_snooping_modified_query fails with absent Mdb entry for port](https://github.com/dentproject/testing/issues/337)
  * Policer: 1
  * Port Isolation: 2
  * Storm Control: 4

*AC3x, TN48M-P-DN*
| Status  | Count |
|-------- |-------|
| PASS    | 202   |
| FAIL    | 10    |
| XPASS   | 0     |
| XFAIL   | 2     |
| SKIPPED | 2     |

[Pytest report](https://github.com/plvisiondevs/dent-test-results/blob/main/2023-05-21/2305220309_basic_infra2_suite_group_functional.html)

Fails:
* Phase 1:
  * IPv4: 1
* Phase 2:
  * IGMP: 7 - [IGMP tests fail on testbed connected to Ixia Card - 10/100/1000 LSM XMVDC16](https://github.com/dentproject/testing/issues/330)
  * Port Isolation: 2