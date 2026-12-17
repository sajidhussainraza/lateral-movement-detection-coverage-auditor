# Checks

## Admin-share access not monitored

Key `admin_share_monitoring`, severity critical, weight 18. PsExec-style movement rides ADMIN$ and C$. Fix: Alert on workstation-to-workstation admin-share writes.

## Remote service creation not alerted

Key `remote_service_creation_alerts`, severity critical, weight 16. New services on remote hosts are classic movement. Fix: Alert on remote service and scheduled-task creation.

## Pass-the-hash indicators not detected

Key `pass_the_hash_indicators`, severity high, weight 14. NTLM relay and hash reuse hide in normal auth noise. Fix: Detect anomalous NTLM patterns and relay signatures.

## RDP anomalies not detected

Key `rdp_anomaly_detection`, severity high, weight 12. Odd-hour RDP from odd hosts precedes ransomware. Fix: Baseline RDP sources, hours and destinations.

## Tiering violations not alerted

Key `tiering_violation_alerts`, severity high, weight 14. Domain admins logging into workstations hand over hashes. Fix: Alert on privileged logons to lower tiers.

## Remote execution tooling not signalled

Key `wmi_psexec_tooling_signals`, severity medium, weight 10. WMI and PsExec patterns deserve named detections. Fix: Detect WMI process creation and PsExec service names.

## East-west traffic not baselined

Key `east_west_traffic_baselined`, severity medium, weight 10. Unbaselined internal traffic hides movement in volume. Fix: Baseline internal flows and alert on new paths.

## Coverage not purple-team validated

Key `purple_team_validated`, severity low, weight 6. Untested detections are assumptions, not coverage. Fix: Validate each detection with controlled movement tests.
