HD-002 — Slow Computer Performance

Ticket Status: Resolved — Hands-On Lab
Priority: Medium
Environment: Windows Laptop
Issue: Slow Application Response and Reduced System Performance

Problem Description

The simulated user reported slow computer performance, including delayed application responses and occasional freezing.

The objective was to investigate system resource utilization, identify potential performance bottlenecks, and verify an appropriate corrective action.

Investigation

Windows Task Manager was used to monitor CPU, memory, and disk utilization.

Initial observations included:

CPU utilization fluctuating between approximately 9% and 35%.

Overall memory utilization around 63–65%.

Disk utilization approximately 1%.

Google Chrome consuming approximately 3,500 MB of RAM.

Closing Chrome reduced overall memory utilization to approximately 38–39% and noticeably improved system responsiveness.

Additional Testing

A follow-up experiment was performed to investigate the relationship between Chrome activity and system performance.

Baseline system memory utilization fluctuated between approximately 28–30%.

Opening Chrome with one tab produced relatively low additional memory usage.

Opening additional tabs increased observed browser memory consumption, with readings reaching approximately 20–30% during testing.

Tabs containing video content appeared particularly resource-intensive.

Closing unnecessary tabs improved application responsiveness and reduced observed buffering.

Root Cause Analysis

The investigation identified resource-intensive Google Chrome activity as a significant contributing factor to reduced laptop responsiveness.

The results support the hypothesis that additional browser workloads increased system resource demand.

However, the investigation did not establish that Chrome was the sole cause of the original performance problem.

Resolution

Closed unnecessary Chrome tabs and browser windows, particularly those running resource-intensive content.

Recommended limiting unnecessary background browser activity and monitoring memory usage through Task Manager.

Verification

After reducing Chrome activity:

Memory utilization decreased.

Application responsiveness improved.

Previously observed delays and buffering were reduced.

The corrective action was verified through direct observation and repeated browser workload testing.

Final Status

Resolved — Hands-On Lab

The performance improvement was demonstrated on the test laptop. The original employee scenario was simulated and was not independently verified on a company device.

Lessons Learned

High resource utilization should be investigated rather than automatically treated as a confirmed problem.

Controlled experiments help distinguish hypotheses from evidence.

Browser tabs and extensions can contribute significantly to resource consumption.

Troubleshooting requires verification after implementing corrective actions.

Clear documentation makes technical findings easier to communicate and reproduce.
