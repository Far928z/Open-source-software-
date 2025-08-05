# Open-source-software-
Working on how to Log Analysis and Alert System
7. Log Analysis and Alert System
Description: Create a script to analyze system logs (/var/log/syslog or /var/log/auth.log) for errors or failed logins, generate a report, and alert via email if issues are found. Schedule it to run daily.

#!/bin/bash

LOG_FILE="/var/log/auth.log"
REPORT_FILE="/home/$USER/myproject/docs/log_report.txt"
ALERT_THRESHOLD=0  # alert if any failed login attempts

mkdir -p "/home/$USER/myproject/docs"

echo "===== Log Analysis Report: $(date) =====" > "$REPORT_FILE"
echo "" >> "$REPORT_FILE"

# Count failed login attempts
FAILED_COUNT=$(grep -i "Failed password" "$LOG_FILE" | wc -l)
echo "Number of failed login attempts: $FAILED_COUNT" >> "$REPORT_FILE"

# List last 10 failed login attempts
echo "" >> "$REPORT_FILE"
echo "Last 10 failed login attempts:" >> "$REPORT_FILE"
grep -i "Failed password" "$LOG_FILE" | tail -n 10 >> "$REPORT_FILE"

# List recent error messages
echo "" >> "$REPORT_FILE"
echo "Recent system errors:" >> "$REPORT_FILE"
grep -i "error" "$LOG_FILE" | tail -n 10 >> "$REPORT_FILE"

# Optional email alert
if [ "$FAILED_COUNT" -gt "$ALERT_THRESHOLD" ]; then
    echo "" >> "$REPORT_FILE"
    echo "ALERT: Failed login attempts detected!" >> "$REPORT_FILE"
    # Uncomment to send email (requires mailutils)
    # mail -s "Security Alert: Failed Logins on $(hostname)" adamfuad1235@gmail.com< "$REPORT_FILE"
fi


SAMPLE REPORT
===== Log Analysis Report: Mon Aug 4 02:00:01 UTC 2025 =====

Number of failed login attempts: 3

Last 10 failed login attempts:
Aug  3 22:14:05 server sshd[1234]: Failed password for invalid user test from 192.168.1.100 port 45824 ssh2
Aug  3 22:15:33 server sshd[1250]: Failed password for root from 192.168.1.101 port 34412 ssh2

Recent system errors:
Aug  3 21:54:21 server kernel: [159873.491765] error: unexpected I/O error on device sda
Aug  3 22:00:01 server CRON[1356]: (root) CMD (run-parts /etc/cron.hourly)
Skills Used:
- Text processing (Week 3): Use grep, awk to parse logs.
- Scripting (Week 6): Write analyze_logs.sh with functions.
- Automation (Week 4): Schedule with cron.
- Security (Week 5): Audit logs for security events.

Deliverables:
- Script: ~/myproject/scripts/analyze_logs.sh
- Documentation: ~/myproject/docs/project_readme.md
- Screenshots: cat ~/myproject/docs/log_report.txt, tail ~/myproject/logs/analyze.log
- Optional: Email alerts with mailutils.
