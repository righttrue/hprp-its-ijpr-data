# Public-data MILP versus proposed heuristic

Status: all 120 instances and 600 independent 60-second runs completed and independently validated.

Best-of-five comparison: 0 better, 72 tied, 48 worse than the MILP incumbent. The mean relative incumbent difference is 3.17%, with a maximum of 43.49%. These results do not demonstrate a solution-quality advantage over MILP on this dataset.

The existing 3,600-second HPRP MILP runs are reused. No Uchoa instances, MILP warm starts, parameter changes, or outcome-based exclusions are included.

Each source size (25, 50, 99) denotes the parent delivery dataset, not the solved customer count (5 or 7). Each source-size/customer-count group contains 20 instances: five part assignments and four stage-2 processing scenarios.

All makespans are in minutes. Best and Mean are respectively the minimum and average across five runs. MILP Time is elapsed wall time in seconds. Gap = 100 (objective - MILP LB) / objective, computed per instance before averaging; it is a bound-based gap, not a known error from the optimum. B/T/W counts compare heuristic Best with the MILP incumbent using a 0.005-minute tolerance. Best-of-five uses 300 seconds in total.

The grouped table reports means of these instance-level quantities over the 20 instances in each row; B/T/W are counts, not means.

| Source | Customers | MILP Obj | LB | MILP Gap (%) | MILP Time (s) | Heuristic Best | Heuristic Mean | Heuristic Gap (%) | B/T/W |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 25 | 5 | 457.61 | 457.61 | 0.00 | 0.52 | 481.78 | 481.78 | 3.43 | 0/8/12 |
| 25 | 7 | 513.79 | 485.93 | 5.92 | 2891.34 | 513.79 | 513.91 | 5.92 | 0/20/0 |
| 50 | 5 | 401.51 | 401.51 | 0.00 | 0.52 | 438.85 | 438.85 | 7.47 | 0/8/12 |
| 50 | 7 | 471.30 | 436.64 | 7.56 | 3334.53 | 475.32 | 476.37 | 8.41 | 0/9/11 |
| 99 | 5 | 408.66 | 408.66 | 0.00 | 0.68 | 428.46 | 429.14 | 3.69 | 0/12/8 |
| 99 | 7 | 476.27 | 448.81 | 5.86 | 3358.78 | 477.88 | 478.25 | 6.14 | 0/15/5 |

## Complete instance-level results

| Instance | MILP status | MILP Obj | LB | Heuristic Best | Heuristic Mean | Run SD | Bound gap (%) | Outcome |
|---|---|---:|---:|---:|---:|---:|---:|---|
| ex_src025_w5_f1_b0 | optimal | 670.4333 | 670.4333 | 735.6500 | 735.6500 | 0.0000 | 8.8652 | worse |
| ex_src025_w5_f1_b1 | optimal | 295.5667 | 295.5667 | 295.5667 | 295.5667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f1_b2 | optimal | 354.4667 | 354.4667 | 354.4667 | 354.4667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f1_b3 | optimal | 381.1667 | 381.1667 | 382.2167 | 382.2167 | 0.0000 | 0.2747 | worse |
| ex_src025_w5_f1_b4 | optimal | 500.0667 | 500.0667 | 502.0667 | 502.0667 | 0.0000 | 0.3984 | worse |
| ex_src025_w5_f2_b0 | optimal | 676.5833 | 676.5833 | 735.6500 | 735.6500 | 0.0000 | 8.0292 | worse |
| ex_src025_w5_f2_b1 | optimal | 285.5667 | 285.5667 | 285.5667 | 285.5667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f2_b2 | optimal | 362.4667 | 362.4667 | 362.4667 | 362.4667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f2_b3 | optimal | 382.7667 | 382.7667 | 382.7667 | 382.7667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f2_b4 | optimal | 507.2167 | 507.2167 | 518.0667 | 518.0667 | 0.0000 | 2.0943 | worse |
| ex_src025_w5_f3_b0 | optimal | 678.2833 | 678.2833 | 798.6500 | 798.6500 | 0.0000 | 15.0713 | worse |
| ex_src025_w5_f3_b1 | optimal | 347.5667 | 347.5667 | 347.5667 | 347.5667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f3_b2 | optimal | 366.9667 | 366.9667 | 366.9667 | 366.9667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f3_b3 | optimal | 394.9500 | 394.9500 | 402.3500 | 402.3500 | 0.0000 | 1.8392 | worse |
| ex_src025_w5_f3_b4 | optimal | 508.2167 | 508.2167 | 523.5667 | 523.5667 | 0.0000 | 2.9318 | worse |
| ex_src025_w5_f4_b0 | optimal | 689.5833 | 689.5833 | 839.1167 | 839.1167 | 0.0000 | 17.8203 | worse |
| ex_src025_w5_f4_b1 | optimal | 376.0667 | 376.0667 | 376.0667 | 376.0667 | 0.0000 | 0.0000 | tie |
| ex_src025_w5_f4_b2 | optimal | 376.4667 | 376.4667 | 396.7500 | 396.7500 | 0.0000 | 5.1124 | worse |
| ex_src025_w5_f4_b3 | optimal | 481.9500 | 481.9500 | 489.3500 | 489.3500 | 0.0000 | 1.5122 | worse |
| ex_src025_w5_f4_b4 | optimal | 515.9333 | 515.9333 | 540.7833 | 540.7833 | 0.0000 | 4.5952 | worse |
| ex_src025_w7_f1_b0 | optimal | 567.4667 | 567.4667 | 567.4667 | 567.4667 | 0.0000 | 0.0000 | tie |
| ex_src025_w7_f1_b1 | time_limit_feasible | 331.1500 | 287.0167 | 331.1500 | 332.0767 | 1.2928 | 13.3273 | tie |
| ex_src025_w7_f1_b2 | time_limit_feasible | 505.0000 | 475.7000 | 505.0000 | 505.0000 | 0.0000 | 5.8020 | tie |
| ex_src025_w7_f1_b3 | time_limit_feasible | 382.4667 | 357.0000 | 382.4667 | 382.4667 | 0.0000 | 6.6585 | tie |
| ex_src025_w7_f1_b4 | time_limit_feasible | 631.5500 | 599.9500 | 631.5500 | 631.5500 | 0.0000 | 5.0036 | tie |
| ex_src025_w7_f2_b0 | optimal | 576.4667 | 576.4667 | 576.4667 | 576.4667 | 0.0000 | 0.0000 | tie |
| ex_src025_w7_f2_b1 | time_limit_feasible | 337.3500 | 287.0167 | 337.3500 | 337.3500 | 0.0000 | 14.9202 | tie |
| ex_src025_w7_f2_b2 | time_limit_feasible | 515.0000 | 475.7000 | 515.0000 | 515.0000 | 0.0000 | 7.6311 | tie |
| ex_src025_w7_f2_b3 | time_limit_feasible | 391.4667 | 351.1667 | 391.4667 | 391.4667 | 0.0000 | 10.2946 | tie |
| ex_src025_w7_f2_b4 | time_limit_feasible | 641.5500 | 599.9500 | 641.5500 | 641.5500 | 0.0000 | 6.4843 | tie |
| ex_src025_w7_f3_b0 | optimal | 579.4667 | 579.4667 | 579.4667 | 579.4667 | 0.0000 | 0.0000 | tie |
| ex_src025_w7_f3_b1 | time_limit_feasible | 400.3500 | 362.0000 | 400.3500 | 400.3500 | 0.0000 | 9.5791 | tie |
| ex_src025_w7_f3_b2 | time_limit_feasible | 516.0000 | 475.7000 | 516.0000 | 516.0000 | 0.0000 | 7.8101 | tie |
| ex_src025_w7_f3_b3 | time_limit_feasible | 469.7000 | 458.0000 | 469.7000 | 470.7000 | 0.5590 | 2.4910 | tie |
| ex_src025_w7_f3_b4 | time_limit_feasible | 642.5500 | 599.9500 | 642.5500 | 642.5500 | 0.0000 | 6.6298 | tie |
| ex_src025_w7_f4_b0 | optimal | 589.9833 | 589.9833 | 589.9833 | 589.9833 | 0.0000 | 0.0000 | tie |
| ex_src025_w7_f4_b1 | time_limit_feasible | 454.8167 | 440.5000 | 454.8167 | 454.8167 | 0.0000 | 3.1478 | tie |
| ex_src025_w7_f4_b2 | time_limit_feasible | 521.5000 | 475.7000 | 521.5000 | 521.5000 | 0.0000 | 8.7824 | tie |
| ex_src025_w7_f4_b3 | time_limit_feasible | 571.7000 | 560.0000 | 571.7000 | 572.2000 | 0.6847 | 2.0465 | tie |
| ex_src025_w7_f4_b4 | time_limit_feasible | 650.2667 | 599.9500 | 650.2667 | 650.2667 | 0.0000 | 7.7379 | tie |
| ex_src050_w5_f1_b0 | optimal | 435.8833 | 435.8833 | 489.7667 | 489.7667 | 0.0000 | 11.0018 | worse |
| ex_src050_w5_f1_b1 | optimal | 349.6500 | 349.6500 | 405.7500 | 405.7500 | 0.0000 | 13.8262 | worse |
| ex_src050_w5_f1_b2 | optimal | 447.9667 | 447.9667 | 447.9667 | 447.9667 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f1_b3 | optimal | 290.7000 | 290.7000 | 290.7000 | 290.7000 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f1_b4 | optimal | 357.7500 | 357.7500 | 358.7000 | 358.7000 | 0.0000 | 0.2648 | worse |
| ex_src050_w5_f2_b0 | optimal | 445.8833 | 445.8833 | 515.8167 | 515.8167 | 0.0000 | 13.5578 | worse |
| ex_src050_w5_f2_b1 | optimal | 345.0500 | 345.0500 | 416.2167 | 416.2167 | 0.0000 | 17.0985 | worse |
| ex_src050_w5_f2_b2 | optimal | 457.9667 | 457.9667 | 457.9667 | 457.9667 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f2_b3 | optimal | 302.8667 | 302.8667 | 302.8667 | 302.8667 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f2_b4 | optimal | 365.1833 | 365.1833 | 380.1167 | 380.1167 | 0.0000 | 3.9286 | worse |
| ex_src050_w5_f3_b0 | optimal | 446.8833 | 446.8833 | 522.8167 | 522.8167 | 0.0000 | 14.5239 | worse |
| ex_src050_w5_f3_b1 | optimal | 407.0500 | 407.0500 | 541.2167 | 541.2167 | 0.0000 | 24.7898 | worse |
| ex_src050_w5_f3_b2 | optimal | 490.4000 | 490.4000 | 490.4000 | 490.4000 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f3_b3 | optimal | 304.2500 | 304.2500 | 304.2500 | 304.2500 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f3_b4 | optimal | 369.9000 | 369.9000 | 386.6167 | 386.6167 | 0.0000 | 4.3238 | worse |
| ex_src050_w5_f4_b0 | optimal | 452.3833 | 452.3833 | 548.3167 | 548.3167 | 0.0000 | 17.4960 | worse |
| ex_src050_w5_f4_b1 | optimal | 481.7000 | 481.7000 | 603.7167 | 603.7167 | 0.0000 | 20.2109 | worse |
| ex_src050_w5_f4_b2 | optimal | 588.8833 | 588.8833 | 588.8833 | 588.8833 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f4_b3 | optimal | 309.7500 | 309.7500 | 309.7500 | 309.7500 | 0.0000 | 0.0000 | tie |
| ex_src050_w5_f4_b4 | optimal | 380.1000 | 380.1000 | 415.1667 | 415.1667 | 0.0000 | 8.4464 | worse |
| ex_src050_w7_f1_b0 | time_limit_feasible | 489.7667 | 460.0667 | 489.7667 | 489.7667 | 0.0000 | 6.0641 | tie |
| ex_src050_w7_f1_b1 | time_limit_feasible | 379.5167 | 336.9667 | 386.0167 | 386.2967 | 0.1565 | 12.7067 | worse |
| ex_src050_w7_f1_b2 | time_limit_feasible | 485.2667 | 451.7667 | 485.8167 | 485.8167 | 0.0000 | 7.0088 | worse |
| ex_src050_w7_f1_b3 | time_limit_feasible | 384.9333 | 357.2833 | 393.7333 | 397.9933 | 3.8888 | 9.2575 | worse |
| ex_src050_w7_f1_b4 | time_limit_feasible | 504.8667 | 472.3000 | 505.5000 | 507.7100 | 1.2371 | 6.5678 | worse |
| ex_src050_w7_f2_b0 | time_limit_feasible | 498.7667 | 460.0667 | 498.7667 | 498.7667 | 0.0000 | 7.7591 | tie |
| ex_src050_w7_f2_b1 | time_limit_feasible | 386.3667 | 336.9667 | 386.3667 | 386.3667 | 0.0000 | 12.7858 | tie |
| ex_src050_w7_f2_b2 | time_limit_feasible | 495.2667 | 451.7667 | 495.8167 | 495.8167 | 0.0000 | 8.8843 | worse |
| ex_src050_w7_f2_b3 | time_limit_feasible | 398.2000 | 357.2833 | 422.1167 | 424.1167 | 1.1180 | 15.3591 | worse |
| ex_src050_w7_f2_b4 | time_limit_feasible | 516.3000 | 472.3000 | 516.3000 | 516.3000 | 0.0000 | 8.5222 | tie |
| ex_src050_w7_f3_b0 | time_limit_feasible | 501.7667 | 460.0667 | 501.7667 | 501.7667 | 0.0000 | 8.3106 | tie |
| ex_src050_w7_f3_b1 | time_limit_feasible | 465.2000 | 452.0000 | 475.6833 | 475.6833 | 0.0000 | 4.9788 | worse |
| ex_src050_w7_f3_b2 | optimal | 496.2667 | 496.2667 | 496.8167 | 497.3167 | 0.6847 | 0.1107 | worse |
| ex_src050_w7_f3_b3 | time_limit_feasible | 399.5833 | 357.2833 | 408.8833 | 412.6400 | 6.5972 | 12.6197 | worse |
| ex_src050_w7_f3_b4 | time_limit_feasible | 520.8000 | 472.3000 | 520.8000 | 520.8000 | 0.0000 | 9.3126 | tie |
| ex_src050_w7_f4_b0 | time_limit_feasible | 509.7667 | 460.0667 | 509.7667 | 510.9667 | 1.0954 | 9.7496 | tie |
| ex_src050_w7_f4_b1 | time_limit_feasible | 554.5000 | 545.0000 | 560.2667 | 560.2667 | 0.0000 | 2.7249 | worse |
| ex_src050_w7_f4_b2 | optimal | 503.5667 | 503.5667 | 503.5667 | 503.5667 | 0.0000 | 0.0000 | tie |
| ex_src050_w7_f4_b3 | time_limit_feasible | 405.0833 | 357.2833 | 418.3833 | 425.1100 | 10.3849 | 14.6038 | worse |
| ex_src050_w7_f4_b4 | time_limit_feasible | 530.3000 | 472.3000 | 530.3000 | 530.3000 | 0.0000 | 10.9372 | tie |
| ex_src099_w5_f1_b0 | optimal | 385.5667 | 385.5667 | 385.5667 | 385.5667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f1_b1 | optimal | 411.6833 | 411.6833 | 412.3833 | 412.3833 | 0.0000 | 0.1697 | worse |
| ex_src099_w5_f1_b2 | optimal | 367.7667 | 367.7667 | 369.3333 | 369.3333 | 0.0000 | 0.4242 | worse |
| ex_src099_w5_f1_b3 | optimal | 388.1667 | 388.1667 | 388.1667 | 388.1667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f1_b4 | optimal | 403.1500 | 403.1500 | 403.1500 | 403.1500 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f2_b0 | optimal | 391.7667 | 391.7667 | 391.7667 | 391.7667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f2_b1 | optimal | 424.3833 | 424.3833 | 427.3833 | 427.3833 | 0.0000 | 0.7019 | worse |
| ex_src099_w5_f2_b2 | optimal | 373.3667 | 373.3667 | 373.3667 | 373.3667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f2_b3 | optimal | 392.2667 | 392.2667 | 465.4500 | 465.4500 | 0.0000 | 15.7231 | worse |
| ex_src099_w5_f2_b4 | optimal | 412.1500 | 412.1500 | 412.1500 | 412.1500 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f3_b0 | optimal | 392.7667 | 392.7667 | 392.7667 | 392.7667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f3_b1 | optimal | 428.8833 | 428.8833 | 428.8833 | 428.8833 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f3_b2 | optimal | 398.1000 | 398.1000 | 399.4500 | 399.4500 | 0.0000 | 0.3380 | worse |
| ex_src099_w5_f3_b3 | optimal | 396.7667 | 396.7667 | 534.9500 | 534.9500 | 0.0000 | 25.8311 | worse |
| ex_src099_w5_f3_b4 | optimal | 415.1500 | 415.1500 | 415.1500 | 415.1500 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f4_b0 | optimal | 398.2667 | 398.2667 | 398.2667 | 398.2667 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f4_b1 | optimal | 438.3833 | 438.3833 | 438.3833 | 438.3833 | 0.0000 | 0.0000 | tie |
| ex_src099_w5_f4_b2 | optimal | 480.1000 | 480.1000 | 481.4500 | 481.4500 | 0.0000 | 0.2804 | worse |
| ex_src099_w5_f4_b3 | optimal | 406.2667 | 406.2667 | 582.9500 | 582.9500 | 0.0000 | 30.3085 | worse |
| ex_src099_w5_f4_b4 | optimal | 468.2000 | 468.2000 | 468.2000 | 481.9000 | 12.5063 | 0.0000 | tie |
| ex_src099_w7_f1_b0 | time_limit_feasible | 439.0000 | 412.3000 | 439.0000 | 439.0000 | 0.0000 | 6.0820 | tie |
| ex_src099_w7_f1_b1 | time_limit_feasible | 454.8833 | 424.8333 | 454.8833 | 454.8833 | 0.0000 | 6.6061 | tie |
| ex_src099_w7_f1_b2 | time_limit_feasible | 458.1333 | 427.6833 | 458.1333 | 458.1333 | 0.0000 | 6.6465 | tie |
| ex_src099_w7_f1_b3 | time_limit_feasible | 457.1167 | 424.2333 | 457.1167 | 457.1167 | 0.0000 | 7.1936 | tie |
| ex_src099_w7_f1_b4 | time_limit_feasible | 430.8667 | 397.3667 | 430.8667 | 430.8667 | 0.0000 | 7.7750 | tie |
| ex_src099_w7_f2_b0 | time_limit_feasible | 449.0000 | 412.3000 | 449.0000 | 449.0000 | 0.0000 | 8.1737 | tie |
| ex_src099_w7_f2_b1 | time_limit_feasible | 467.5833 | 424.8333 | 467.5833 | 468.7833 | 1.6432 | 9.1428 | tie |
| ex_src099_w7_f2_b2 | time_limit_feasible | 470.7833 | 427.6833 | 472.4167 | 472.5900 | 0.2222 | 9.4690 | worse |
| ex_src099_w7_f2_b3 | time_limit_feasible | 467.9833 | 424.2333 | 467.9833 | 467.9833 | 0.0000 | 9.3486 | tie |
| ex_src099_w7_f2_b4 | time_limit_feasible | 439.5167 | 397.3667 | 439.5167 | 439.5167 | 0.0000 | 9.5901 | tie |
| ex_src099_w7_f3_b0 | time_limit_feasible | 486.8833 | 458.0000 | 486.8833 | 486.8833 | 0.0000 | 5.9323 | tie |
| ex_src099_w7_f3_b1 | time_limit_feasible | 472.0833 | 455.0000 | 472.0833 | 473.5667 | 0.9256 | 3.6187 | tie |
| ex_src099_w7_f3_b2 | time_limit_feasible | 471.7833 | 455.0000 | 479.3667 | 482.2333 | 1.6025 | 5.0831 | worse |
| ex_src099_w7_f3_b3 | time_limit_feasible | 471.4333 | 424.2333 | 472.4833 | 472.4833 | 0.0000 | 10.2120 | worse |
| ex_src099_w7_f3_b4 | optimal | 442.8667 | 442.8667 | 442.8667 | 442.8667 | 0.0000 | 0.0000 | tie |
| ex_src099_w7_f4_b0 | time_limit_feasible | 583.8833 | 555.0000 | 583.8833 | 583.8833 | 0.0000 | 4.9468 | tie |
| ex_src099_w7_f4_b1 | time_limit_feasible | 563.1000 | 552.5000 | 563.1000 | 563.9167 | 1.4806 | 1.8824 | tie |
| ex_src099_w7_f4_b2 | time_limit_feasible | 564.2500 | 552.5000 | 585.5167 | 585.5167 | 0.0000 | 5.6389 | worse |
| ex_src099_w7_f4_b3 | time_limit_feasible | 481.4333 | 455.5000 | 481.9833 | 481.9833 | 0.0000 | 5.4947 | worse |
| ex_src099_w7_f4_b4 | optimal | 452.8667 | 452.8667 | 452.8667 | 453.8000 | 0.5217 | 0.0000 | tie |

## Scope of interpretation

These are derived computational instances combining a published travel-time matrix, slicer-estimated stage-1 durations, and literature-based stage-2 scenarios. They are not observed mobile-production field trials. Nested customer subsets and shared source matrices are not independent geographic samples. No population-level significance or physical feasibility claim is made.

The existing random-35 table is not modified. Its provenance differs from the current one-thread MILP records; it requires separate reconciliation before combining both datasets in manuscript claims.
