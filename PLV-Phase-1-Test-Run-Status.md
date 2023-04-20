
| Phase  | Features                                               | SoW Count | Real Count |
| ------ | ------------------------------------------------------ | --------- | ---------- |
| Phase1 | Specified tests are ported from tests provided by MISL | 124       | 128        |
|        | VLAN                                                   | 21        | 21         |
|        | Bridging                                               | 28        | 28         |
|        | IPv4 Routing                                           | 30        | 30         |
|        | L1                                                     | 21        | 21         |
|        | ACL                                                    | 14        | 18         |
|        | QoS                                                    | 10        | 10         |


|#                  |Test case                                                         |Upstream|Status|Comment|
|-------------------|------------------------------------------------------------------|--------|------|-------|
|VLAN (21 tests)    |
|1                  |test_basic_functionality                                          |+       |PASS  |       |
|2                  |test_default_configuration_broadcast                              |+       |PASS  |       |
|3                  |test_default_configuration_multicast                              |+       |PASS  |       |
|4                  |test_default_configuration_unicast                                |+       |PASS  |       |
|5                  |test_tagged_broadcast                                             |+       |PASS  |       |
|6                  |test_tagged_multicast                                             |+       |PASS  |       |
|7                  |test_tagged_unicast                                               |+       |PASS  |       |
|8                  |test_untagged_broadcast                                           |+       |PASS  |       |
|9                  |test_untagged_multicast                                           |+       |PASS  |       |
|10                 |test_untagged_unicast                                             |+       |PASS  |       |
|11                 |test_default_configuration_uknown_unicast                         |+       |PASS  |       |
|12                 |test_default_configuration_pvid_change                            |+       |PASS  |       |
|13                 |test_tagged_size                                                  |+       |PASS  |       |
|14                 |test_packert_priority                                             |+       |PASS  |       |
|15                 |test_switching_modes_via_cli                                      |+       |PASS  |       |
|16                 |test_vlan_with_increment_macs                                     |+       |PASS  |       |
|17                 |test_add_port_to_vlan_wo_bridge                                   |+       |PASS  |       |
|18                 |test_maximum_vlans                                                |+       |PASS  |       |
|19                 |test_all_supported_modes_unicast                                  |+       |PASS  |       |
|20                 |test_all_supported_modes_multicast                                |+       |PASS  |       |
|21                 |test_all_supported_modes_broadcast                                |+       |PASS  |       |
|                   |
|Bridging (21 tests)|
|1                  |test_bridging_admin_state_down_up                                 |+       |PASS  |       |
|2                  |test_bridging_ageing_refresh                                      |+       |PASS  |       |
|3                  |test_bridging_ageing_under_continue                               |+       |PASS  |       |
|4                  |test_bridging_bum_traffic_bridge_with_routing_information_field   |+       |PASS  |       |
|5                  |test_bridging_bum_traffic_bridge_without_routing_information_field|+       |PASS  |       |
|6                  |test_bridging_bum_traffic_port_with_routing_information_field     |+       |PASS  |       |
|7                  |test_bridging_bum_traffic_port_without_routing_information_field  |+       |PASS  |       |
|8                  |test_bridging_backward_forwarding                                 |+       |PASS  |       |
|9                  |test_bridging_forward_block_different_packets                     |+       |PASS  |       |
|10                 |test_bridging_fdb_flush_on_down                                   |+       |PASS  |       |
|11                 |test_bridging_traffic_from_nomaster                               |+       |PASS  |       |
|12                 |test_bridging_unregistered_traffic                                |+       |PASS  |       |
|13                 |test_bridging_wrong_fcs                                           |+       |PASS  |       |
|14                 |test_bridging_full_fdb_traffic                                    |+       |PASS  |       |
|15                 |test_bridging_jumbo_frame_max                                     |+       |PASS  |       |
|16                 |test_bridging_jumbo_frame_min                                     |+       |PASS  |       |
|17                 |test_bridging_jumbo_frame_value_out_of_bounds                     |+       |PASS  |       |
|18                 |test_bridging_learning_address                                    |+       |PASS  |       |
|19                 |est_bridging_learning_address_rate                                |+       |PASS  |       |
|20                 |test_bridging_learning_illegal_address                            |+       |PASS  |       |
|21                 |test_bridging_relearning_on_different_vlans                       |+       |PASS  |       |
|22                 |test_bridging_mac_table_size                                      |+       |PASS  |       |
|23                 |test_bridging_packets_oversize                                    |+       |FAIL  |https://github.com/dentproject/testing/issues/308|
|24                 |test_bridging_packets_undersize                                   |+       |FAIL  |https://github.com/dentproject/testing/issues/308|
|25                 |test_bridging_remove_restore_from_vlan                            |+       |PASS  |       |
|26                 |test_bridging_robustness_macs                                     |+       |PASS  |       |
|27                 |test_bridging_static_entries                                      |+       |PASS  |       |
|28                 |test_bridging_unregistered_traffic_ipv6                           |+       |PASS  |       |
|                   |
|IPv4 (30 tests)    |
|1                  |test_ipv4_bm_traffic_forwarding                                   |+       |PASS  |       |
|2                  |test_ipv4_addr                                                    |+       |PASS  |       |
|3                  |test_ipv4_arp_reachable_timeout                                   |+       |PASS  |       |
|4                  |test_ipv4_checksum                                                |+       |PASS  |       |
|5                  |test_ipv4_class_a_dis                                             |+       |PASS  |       |
|6                  |test_ipv4_class_b_dis                                             |+       |PASS  |       |
|7                  |test_ipv4_class_c_dis                                             |+       |PASS  |       |
|8                  |test_ipv4_class_d_dis                                             |+       |PASS  |       |
|9                  |test_ipv4_class_e_dis                                             |+       |PASS  |       |
|10                 |test_ipv4_default_gw                                              |+       |PASS  |       |
|11                 |test_ipv4_dynamic_arp                                             |+       |PASS  |       |
|12                 |test_ipv4_en_dis_fwd                                              |+       |PASS  |       |
|13                 |test_ipv4_fragmentation                                           |+       |XFAIL |DENT does not support fragmentation|
|14                 |test_ipv4_fwd_disable                                             |+       |PASS  |       |
|15                 |test_ipv4_icmp_disabled                                           |+       |PASS  |       |
|16                 |test_ipv4_oversized_mtu                                           |+       |XFAIL |DENT does not support fragmentation|
|17                 |test_ipv4_nexthop_route                                           |+       |PASS  |       |
|18                 |test_ipv4_nexthop_static_route                                    |+       |PASS  |       |
|19                 |test_ipv4_not_connected_gw                                        |+       |PASS  |       |
|20                 |test_ipv4_ping_stability                                          |+       |PASS  |       |
|21                 |test_ipv4_ping_size                                               |+       |PASS  |       |
|22                 |test_ipv4_ping_static_ip                                          |+       |PASS  |       |
|23                 |test_ipv4_random_routing                                          |+       |PASS  |       |
|24                 |test_ipv4_replace_dyn_stat_arp                                    |+       |PASS  |       |
|25                 |test_ipv4_arp_aging                                               |+       |PASS  |       |
|26                 |test_ipv4_static_arp                                              |+       |PASS  |       |
|27                 |test_ipv4_static_arp_with_traffic                                 |+       |PASS  |       |
|28                 |test_ipv4_static_route_over_static_arp                            |+       |PASS  |       |
|29                 |test_ipv4_route_btw_vlan_devices                                  |+       |PASS  |       |
|30                 |test_ipv4_two_routes_to_same_net                                  |+       |PASS  |       |
|                   |
|L1 (21 tests)      |
|1                  |test_l1_autodetect_10_full                                        |+       |FAIL  |https://github.com/dentproject/testing/issues/308|
|2                  |test_l1_autodetect_10_half                                        |+       |PASS  |       |
|3                  |test_l1_autodetect_100_full                                       |+       |FAIL  |https://github.com/dentproject/testing/issues/308|
|4                  |test_l1_autodetect_100_half                                       |+       |PASS  |       |
|5                  |test_l1_autodetect_1000_full                                      |+       |PASS  |       |
|6                  |test_l1_settings_autodetect                                       |+       |FAIL  |https://github.com/dentproject/testing/issues/205|
|7                  |test_l1_autoneg_10_full                                           |+       |PASS  |       |
|8                  |test_l1_autoneg_10_half                                           |+       |PASS  |       |
|9                  |test_l1_autoneg_100_full                                          |+       |PASS  |       |
|10                 |test_l1_autoneg_100_half                                          |+       |PASS  |       |
|11                 |test_l1_autoneg_1000_full                                         |+       |PASS  |       |
|12                 |test_l1_settings_autoneg                                          |+       |FAIL  |https://github.com/dentproject/testing/issues/205|
|13                 |test_l1_forced_speed_10_full                                      |+       |PASS  |       |
|14                 |test_l1_forced_speed_10_half                                      |+       |PASS  |       |
|15                 |test_l1_forced_speed_100_full                                     |+       |PASS  |       |
|16                 |test_l1_forced_speed_100_half                                     |+       |PASS  |       |
|17                 |test_l1_forced_speed_1000_full                                    |+       |PASS  |       |
|18                 |test_l1_forced_speed_10000_full                                   |+       |PASS  |       |
|19                 |test_l1_mixed_speed                                               |+       |PASS  |       |
|20                 |test_link_up_state_software_power_cycle                           |+       |FAIL  |https://github.com/dentproject/testing/issues/309|
|21                 |test_l1_port_state_status                                         |+       |PASS  |       |
|                   |
|ACL (18 tests)     |
|1                  |test_acl_rule_deletion                                            |+       |PASS  |       |
|2                  |test_acl_addition_deletion_under_traffic                          |+       |PASS  |       |
|3                  |test_acl_skip_sw_hw_selector[pass]                                |+       |PASS  |       |
|4                  |test_acl_skip_sw_hw_selector[drop]                                |+       |PASS  |       |
|5                  |test_acl_skip_sw_hw_selector[trap]                                |+       |PASS  |       |
|6                  |test_acl_rule_without_qdisc                                       |+       |PASS  |       |
|7                  |test_acl_all_selectors[shared_block-tagged-pass]                  |+       |PASS  |       |
|8                  |test_acl_all_selectors[shared_block-tagged-drop]                  |+       |PASS  |       |
|9                  |test_acl_all_selectors[shared_block-tagged-trap]                  |+       |PASS  |       |
|10                 |test_acl_all_selectors[shared_block-untagged-pass]                |+       |PASS  |       |
|11                 |test_acl_all_selectors[shared_block-untagged-drop]                |+       |PASS  |       |
|12                 |test_acl_all_selectors[shared_block-untagged-trap]                |+       |PASS  |       |
|13                 |test_acl_all_selectors[port-tagged-pass]                          |+       |PASS  |       |
|14                 |test_acl_all_selectors[port-tagged-drop]                          |+       |PASS  |       |
|15                 |test_acl_all_selectors[port-tagged-trap]                          |+       |PASS  |       |
|16                 |test_acl_all_selectors[port-untagged-pass]                        |+       |PASS  |       |
|17                 |test_acl_all_selectors[port-untagged-drop]                        |+       |PASS  |       |
|18                 |test_acl_all_selectors[port-untagged-trap]                        |+       |PASS  |       |
|                   |
|QoS (10 tests)     |
|1                  |test_qos_class_precedence[L2]                                     |+       |PASS  |       |
|2                  |test_qos_class_precedence[L3]                                     |+       |PASS  |       |
|3                  |test_qos_shaper[L2]                                               |+       |PASS  |       |
|4                  |test_qos_shaper[L3]                                               |+       |PASS  |       |
|5                  |test_qos_dscp_remarking                                           |+       |PASS  |       |
|6                  |test_qos_default_prio                                             |+       |PASS  |       |
|7                  |test_qos_trust_mode[L2, SP]                                       |+       |PASS  |       |
|8                  |test_qos_trust_mode[L2, WRR]                                      |+       |PASS  |       |
|9                  |test_qos_trust_mode[L3, SP]                                       |+       |PASS  |       |
|10                 |test_qos_trust_mode[L3, WRR]                                      |+       |PASS  |       |

Open issues:
* [Wrong result of parse_show method off LinuxEthtoolImpl class](https://github.com/dentproject/testing/issues/205)
  * [PR #311 - Fix parse_show method in Ethtool API](https://github.com/dentproject/testing/pull/311)
* [Observation: IXIA responds with execution result but the task might be still ongoing](https://github.com/dentproject/testing/issues/308)
  * [PR #307 - Update function param, add wait to tests](https://github.com/dentproject/testing/pull/307)
* [L1 port state test fails to wait for device to reboot](https://github.com/dentproject/testing/issues/309)
  * [PR #310 - Refactor l1_port_state test](https://github.com/dentproject/testing/pull/310)