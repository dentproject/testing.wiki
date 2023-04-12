
| Phase  | Features                                               | SoW Count | Real Count |
| ------ | ------------------------------------------------------ | --------- | ---------- |
| Phase1 | Specified tests are ported from tests provided by MISL | 124       | 128        |
|        | VLAN                                                   | 21        | 21         |
|        | Bridging                                               | 28        | 28         |
|        | IPv4 Routing                                           | 30        | 30         |
|        | L1                                                     | 21        | 21         |
|        | ACL                                                    | 14        | 18         |
|        | QoS                                                    | 10        | 10         |


| #                   | MTVL Test case                                       | Test case                                                                                                                                    | Upstream | Test run status |
| ------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------------- |
| VLAN (21 tests)     |
| 1 | 3_1_BasicFunctionality | test_basic_functionality | + | PASS |
| 2 | 3_5_Broadcast | test_default_configuration_broadcast | + | PASS |
| 3 | 3_5_Multicast | test_default_configuration_multicast | + | PASS |
| 4 | 3_5_Unicast | test_default_configuration_unicast | + | PASS |
| 5 | 3_3_1_TrunkModeBroadcast | test_tagged_broadcast | + | PASS |
| 6 | 3_3_1_TrunkModeMulticast | test_tagged_multicast | + | PASS |
| 7 | 3_3_2_TrunkModeUnicast | test_tagged_unicast | + | PASS |
| 8 | 3_2_1_AccessModeBehaviorBroadcast | test_untagged_broadcast | + | PASS |
| 9 | 3_2_1_AccessModeBehaviorMulticast | test_untagged_multicast | + | PASS |
| 10 | 3_2_2_AccessModeBehaviorUnicast | test_untagged_unicast | + | PASS |
| 11 | 3_7_ChangingTheDefaultVID | test_default_configuration_uknown_unicast | + | PASS |
| 12 | 3_5_UnknownUnicast | test_default_configuration_pvid_change | + | PASS |
| 13 | 2_1_1_TaggedSize | test_tagged_size | + | PASS |
| 14 | 2_1_2_Priority | test_packert_priority | + | PASS |
| 15 | 3_6_SwitchingModesThroughCLI | test_switching_modes_via_cli | + | PASS |
| 16 | 3_7_SwitchingModesWithIncMacsBroadcast | test_vlan_with_increment_macs | + | PASS |
| 17 | 3_9_1_TryingToAddPortToVlanWoBridge | test_add_port_to_vlan_wo_bridge | + | PASS |
| 18 | 4_1_1_MaximumVlans | test_maximum_vlans | + | PASS |
| 19 | 3_4_3_AllPortSupportedModesUnicast | test_all_supported_modes_unicast | + | PASS |
| 20 | 3_4_2_AllPortSupportedModesMulticast | test_all_supported_modes_multicast | + | PASS |
| 21 | 3_4_1_AllPortSupportedModesBroadcast | test_all_supported_modes_broadcast | + | PASS |
| | | | |

| Bridging (21 tests) |
| 1                   | Bridging_admin_state_down_up_flow                    | test_bridging_admin_state_down_up                                                                                                            | +        | PASS            |
| 2                   | Bridging_aging_refresh_flow                          | test_bridging_ageing::test_bridging_ageing_refresh                                                                                           | +        | PASS            |
| 3                   | Bridging_aging_under_contin_flow                     | test_bridging_ageing::test_bridging_ageing_under_continue                                                                                    | +        | PASS            |
| 4                   | Bridging_BUMTraffic_BridgeWithRIF_Flow               | test_bridging_bum_traffic_bridge::test_bridging_bum_traffic_bridge_with_routing_information_field                                            | +        | PASS            |
| 5                   | Bridging_BUMTraffic_BridgeNoRIF_Flow                 | test_bridging_bum_traffic_bridge::test_bridging_bum_traffic_bridge_without_routing_information_field                                         | +        | PASS            |
| 6                   | Bridging_BUMTraffic_PortWithRIF_Flow                 | test_bridging_bum_traffic_port::test_bridging_bum_traffic_port_with_routing_information_field                                                | +        | PASS            |
| 7                   | Bridging_BUMTraffic_PortNoRIF_Flow                   | test_bridging_bum_traffic_port::test_bridging_bum_traffic_port_without_routing_information_field                                             | +        | PASS            |
| 8                   | Bridging_backward_forwarding_flow                    | test_bridging_forwarding::test_bridging_backward_forwarding                                                                                  | +        | PASS            |
| 9                   | Bridging_forward_block_diff_packets_flow             | test_bridging_forwarding::test_bridging_forward_block_different_packets                                                                      | +        | PASS            |
| 10                  | Bridging_noFWD_port_down_flow                        | test_bridging_forwarding::test_bridging_fdb_flush_on_down                                                                                    | +        | PASS            |
| 11                  | Bridging_traffic_from_non_slave_flow                 | test_bridging_forwarding::test_bridging_traffic_from_nomaster                                                                                | +        | PASS            |
| 12                  | Bridging_IPv4_MC_flood_enable_disable                | test_bridging_forwarding::test_bridging_unregistered_traffic                                                                                 | +        | PASS            |
| 13                  | Bridging_wrong_FCS_flow                              | test_bridging_forwarding::test_bridging_wrong_fcs                                                                                            | +        | PASS            |
| 14                  | Bridging_full_FDB_traffic_flow                       | test_bridging_full_fdb_traffic                                                                                                               | +        | PASS            |
| 15                  | Bridging_max_jumbo_frame_flow                        | test_bridging_jumbo_frame::test_bridging_jumbo_frame_max                                                                                     | +        | PASS            |
| 16                  | Bridging_mini_jumbo_frames_flow                      | test_bridging_jumbo_frame::test_bridging_jumbo_frame_min                                                                                     | +        | PASS            |
| 17                  | Bridging_learning_jumbo_frames_flow                  | test_bridging_jumbo_frame::test_bridging_jumbo_frame_value_out_of_bounds                                                                     | +        | PASS            |
| 18                  | Bridging_learning_addr_flow                          | test_bridging_learning::test_bridging_learning_address                                                                                       | +        | PASS            |
| 19                  | Bridging_learning_addr_rate_flow                     | test_bridging_learning::test_bridging_learning_address_rate                                                                                  | +        | PASS            |
| 20                  | Bridging_illegal_addr_flow                           | test_bridging_learning::test_bridging_learning_illegal_address                                                                               | +        | PASS            |
| 21                  | Bridging_relearning_on_diff_vlans_flow               | test_bridging_learning::test_bridging_relearning_on_different_vlans                                                                          | +        | PASS            |
| 22                  | Bridging_mac_table_size_flow                         | test_bridging_mac_table_size                                                                                                                 | +        | PASS            |
| 23                  | Bridging_oversize_packets_flow                       | test_bridging_packets::test_bridging_packets_oversize                                                                                        | +        | PASS            |
| 24                  | Bridging_undersize_packets_flow                      | test_bridging_packets::test_bridging_packets_undersize                                                                                       | +        | PASS            |
| 25                  | Bridging_remove_restore_from_vlan_flow               | test_bridging_remove_restore_from_vlan                                                                                                       | +        | PASS            |
| 26                  | Bridging_robustness_macs_flow                        | test_bridging_robustness_macs                                                                                                                | +        | PASS            |
| 27                  | Bridging_static_entries_flow                         | test_bridging_static_entries                                                                                                                 | +        | PASS            |
| 28                  | Bridging_IPv6_MC_flood_enable_disable                | test_bridging_unregistered_traffic_ipv6                                                                                                      | +        | PASS            |
|                     |
| IPv4 (30 tests)     |
| 1                   | BestMatchTrafficForwardingLoopbackInteractFlow.py | test_ipv4_bm_traffic_forwarding| +        | PASS            |
| 2                   | IPv4_addr_flow.py                                    | test_ipv4_addr                                                                                                                               | +        | PASS            |
| 3                   | IPv4_arp_reachable_timeout_flow.py                   | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 4                   | IPv4_checksum_flow.py                                | test_ipv4_crc                                                                                                                                | +        | PASS            |
| 5                   | IPv4_class_A_dis_flow.py                             | test_ipv4_class_x_discarded                                                                                                                  | +        | PASS            |
| 6                   | IPv4_class_B_dis_flow.py                             | test_ipv4_class_x_discarded                                                                                                                  | +        | PASS            |
| 7                   | IPv4_class_C_dis_flow.py                             | test_ipv4_class_x_discarded                                                                                                                  | +        | PASS            |
| 8                   | IPv4_class_D_dis_flow.py                             | test_ipv4_class_x_discarded                                                                                                                  | +        | PASS            |
| 9                   | IPv4_class_E_dis_flow.py                             | test_ipv4_class_x_discarded                                                                                                                  | +        | PASS            |
| 10                  | IPv4_def_gw_flow.py                                  | test_ipv4_gw                                                                                                                                 | +        | PASS            |
| 11                  | IPv4_dynamic_arp_flow.py                             | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 12                  | IPv4_en_dis_fwd_flow.py                              | test_ipv4_ed_dis_fwd                                                                                                                         | +        | PASS            |
| 13                  | IPv4_fragmentation_flow.py                           | test_ipv4_mtu                                                                                                                                | +        | FAIL            |
| 14                  | IPv4_fwd_disable_flow.py                             | test_ipv4_icmp                                                                                                                               | +        | PASS            |
| 15                  | IPv4_icmp_disabled_flow.py                           | test_ipv4_icmp                                                                                                                               | +        | PASS            |
| 16                  | IPv4_mtu_oversized_counter_flow.py                   | test_ipv4_mtu                                                                                                                                | +        | PASS            |
| 17                  | IPv4_nexthop_route_flow.py                           | test_ipv4_routing                                                                                                                            | +        | PASS            |
| 18                  | IPv4_nexthop_static_route_flow.py                    | test_ipv4_routing                                                                                                                            | +        | PASS            |
| 19                  | IPv4_not_connected_gw_flow.py                        | test_ipv4_gw                                                                                                                                 | +        | PASS            |
| 20                  | IPv4_ping_count_flow.py                              | test_ipv4_icmp                                                                                                                               | +        | PASS            |
| 21                  | IPv4_ping_size_flow.py                               | test_ipv4_icmp                                                                                                                               | +        | PASS            |
| 22                  | IPv4_ping_static_ip_flow.py                          | test_ipv4_icmp                                                                                                                               | +        | PASS            |
| 23                  | IPv4_random_routing_flow.py                          | test_ipv4_routing                                                                                                                            | +        | PASS            |
| 24                  | IPv4_replacing_dynamic_static_arp_flow.py            | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 25                  | IPv4_routing_arp_aging_flow.py                       | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 26                  | IPv4_static_arp_flow.py                              | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 27                  | IPv4_static_arp_with_traffic_flow.py                 | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 28                  | IPv4_static_route_over_static_arp_flow.py            | test_ipv4_arp                                                                                                                                | +        | PASS            |
| 29                  | RouteBetweenVlanDevicesFlow.py                       | test_ipv4_routing                                                                                                                            | +        | PASS            |
| 30                  | TwoRoutesToSameNeworkWithDiffAdFlow.py               | test_ipv4_routing                                                                                                                            | +        | PASS            |
|                     |
| L1 (21 tests)       |
| 1                   | Autodetect10Full                                     | test_l1_autodetect_10_full                                                                                                                   | +        | PASS            |
| 2                   | Autodetect10Half                                     | test_l1_autodetect_10_half                                                                                                                   | +        | PASS            |
| 3                   | Autodetect100Full                                    | test_l1_autodetect_100_full                                                                                                                  | +        | PASS            |
| 4                   | Autodetect100Half                                    | test_l1_autodetect_100_half                                                                                                                  | +        | PASS            |
| 5                   | Autodetect1000Full                                   | test_l1_autodetect_1000_full                                                                                                                 | +        | PASS            |
| 6                   | AutoDetectSettings                                   | test_l1_settings_autodetect                                                                                                                  | +        | PASS            |
| 7                   | Autoneg10Full                                        | test_l1_autoneg_10_full                                                                                                                      | +        | PASS            |
| 8                   | Autoneg10Half                                        | test_l1_autoneg_10_half                                                                                                                      | +        | PASS            |
| 9                   | Autoneg100Full                                       | test_l1_autoneg_100_full                                                                                                                     | +        | PASS            |
| 10                  | Autoneg100Half                                       | test_l1_autoneg_100_half                                                                                                                     | +        | PASS            |
| 11                  | Autoneg1000Full                                      | test_l1_autoneg_1000_full                                                                                                                    | +        | PASS            |
| 12                  | AutonegSettings                                      | test_l1_settings_autoneg                                                                                                                     | +        | PASS            |
| 13                  | ForcedSpeed10Full                                    | test_l1_forced_speed_10_full                                                                                                                 | +        | PASS            |
| 14                  | ForcedSpeed10Half                                    | test_l1_forced_speed_10_half                                                                                                                 | +        | PASS            |
| 15                  | ForcedSpeed100Full                                   | test_l1_forced_speed_100_full                                                                                                                | +        | PASS            |
| 16                  | ForcedSpeed100Half                                   | test_l1_forced_speed_100_half                                                                                                                | +        | PASS            |
| 17                  | ForcedSpeed1000Full                                  | test_l1_forced_speed_1000_full                                                                                                               | +        | PASS            |
| 18                  | ForcedSpeed10000Full                                 | test_l1_forced_speed_10000_full                                                                                                              | +        | PASS            |
| 19                  | MixedSpeed                                           | test_l1_mixed_speed                                                                                                                          | +        | PASS            |
| 20                  | LinkUpStateSoftwarePowerCycle                        | test_link_up_state_software_power_cycle                                                                                                      | +        | PASS            |
| 21                  | PortState                                            | test_l1_port_state_status                                                                                                                    | +        | PASS            |
|                     |
| ACL (18 tests)      |
| 1                   | DeleteTheLastRuleWithinAFullQdiscFlow.py             | test_acl_rule_deletion                                                                                                                       | +        | PASS            |
| 2                   | AdditionAndDeletionOfAnIpRuleUnderTrafficFlow.py     | test_acl_addition_deletion_under_traffic                                                                                                     | +        | PASS            |
| 3                   | SkipSwHwSelectorFlow.py                              | test_acl_skip_sw_hw_selector [pass/drop/trap]                                                                                                            | +        | PASS            |
| 4                   | TryToAddARuleWOQdiscFlow.py                          | test_acl_rule_without_qdisc                                                                                                                  | +        | PASS            |
| 5                   | DefineOneRuleWithAllIL2SelectorsTrapFlow.py          | test_acl_all_selectors (parameterized test)<br>    action = pass/drop/trap<br>    traffic = tagged/untagged<br>    qdisc = shared block/port | +        | PASS            |
| 6                   | DefineOneRuleWithAllL2SelectorsTrapFlow.py           | | +                                                                                                                                            | PASS     |
| 7                   | DefineOneRuleWithAllL2SelectorsFlow.py               | | +                                                                                                                                            | PASS     |
| 8                  | DefineOneRuleWithAllIpSelectorsTrapFlow.py           | | +                                                                                                                                            | PASS     |
| 9                  | OneTagIpv4RuleAllSelectorsSharedBlocksFlow.py        | | +                                                                                                                                            | PASS     |
| 10                  | OneUtagIcmpIpv4RuleAllSelectorsSharedBlocksFlow.py   | | +                                                                                                                                            | PASS     |
| 11                  | OneUtagTcpUdpIpv4RuleAllSelectorsSharedBlocksFlow.py | | +                                                                                                                                            | PASS     |
|                     |
| QoS (10 tests)      |
| 1                   | QoSL2ClassPrecedence.py                              | test_qos_class_precedence[L2]                                                                                                                | +        | PASS            |
| 2                   |                                                      | test_qos_class_precedence[L3]                        | +                                                                                                                                            | PASS     |
| 3                   | QosShaperRateLimit.py                                | test_qos_shaper[L2]                                                                                                                          | +        | PASS            |
| 4                   |                                                      | test_qos_shaper[L3]                                  | +                                                                                                                                            | PASS     |
| 5                   | QoSDscpRemarking.py                                  | test_qos_dscp_remarking                                                                                                                      | +        | PASS            |
| 6                   | QoSDefaultPrio.py                                    | test_qos_default_prio                                                                                                                        | +        | PASS            |
| 7                   | QoSL2TrustModeSp.py                                  | test_qos_trust_mode[L2, SP]                                                                                                                  | +        | PASS            |
| 8                   | QoSL2TrustModeWrr.py                                 | test_qos_trust_mode[L2, WRR]                                                                                                                 | +        | PASS            |
| 9                   | QoSL3TrustModeSp.py                                  | test_qos_trust_mode[L3, SP]                                                                                                                  | +        | PASS            |
| 10                  | QoSL3TrustModeWrr.py                                 | test_qos_trust_mode[L3, WRR]                                                                                                                 | +        | PASS            |