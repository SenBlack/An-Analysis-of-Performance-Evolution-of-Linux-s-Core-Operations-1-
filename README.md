# CS340 Paper Reproduction

Name: 申伟华, 唐诗恒, 吴浩，范博睿

Student ID: 1240021926, 1240037734, 1240025700，1240021391

## Paper

An Analysis of Performance Evolution of Linux's Core Operations  
Xiang (Jenny) Ren, Kirk Rodrigues, Luyuan Chen, Camilo Vega, Michael Stumm, and Ding Yuan  
SOSP 2019

- Paper: https://www.eecg.toronto.edu/~stumm/Papers/Ren-sosp-19.pdf
- Original code: https://github.com/LinuxPerfStudy/LEBench
- License: Apache License 2.0. A copy is in `LICENSE`.
- Starting commit: `6aa7801a107d26e45eb65c7d827c7ea08059a3d3`

## What the paper is about

The paper measures how long basic Linux operations take, for example system calls, page faults, and context switches. The authors use their benchmark, LEBench, on Linux 3.0 through 4.20, and compare each version with Linux 4.0. Figure 1 shows that many of these operations became slower. One example in the paper is `select`, which became about twice as slow. They also say that 11 kernel changes explain most of the slowdown. Those changes include security patches, such as Meltdown and Spectre, and a few configuration choices. Later in the paper they turn the 11 changes off and report faster Redis, Apache, and Nginx runs.

The original experiments used Ubuntu 16.04 on an HP server with an Intel Xeon E5-2630 v3 and 128 GB of memory. Our machines are different, so the numbers will not match exactly. I will still use the same benchmark and the same kind of comparison: our time versus the number in the paper.

## What I plan to reproduce

I will start with Figure 1, because it is the main result. Running all 36 kernel versions is too much for this course, so I plan to pick a few versions, including 4.0, and a few tests such as `select`, `mmap`, and context switch. Each test should be run at least three times, and I will write down the average. If that works, I can look at one of the 11 changes and see whether turning it off changes the result.

## First week (11/1-11/9)

This week I created the repository, recorded the paper and the original code commit, and wrote this README. I have not installed a new kernel and I have not run the benchmark yet, so there are no results. Next week I will clone LEBench and try it on the Linux version already installed on the machine.

## Second week (11/9-11/15)

This week we ran LEBench in our Ubuntu 22.04.5 VirtualBox guest. TANG SHIHENG (1240037734) did these runs. Each kernel that boots has three complete runs. The mean wall-clock time is 1629.37 ± 16.23 seconds on `5.15.0-203-generic` and 2150.53 ± 113.56 seconds on `6.8.0-138-generic`. The number after ± is the sample standard deviation. On the mean of the three `kbest` values, 6.8 is slower on 41 of 42 tests. The median ratio is 1.22. The six logs and the full table are in `week2/three-runs/`.

Linux 4.4.302 and 4.15.18 were compiled and installed in this guest. Both stop at `Loading initial ramdisk`, so they have no LEBench results. These two kernels will not be rebuilt in the same virtual machine. Another group member will try them on a different machine.

## Third week (11/16-11/22)

This week we finished the one-factor extension. The kernel stayed `5.15.0-203-generic`. The only change was the boot parameter `mitigations=off`, added in GRUB for that boot. All three runs finished before the guest was rebooted. The mean wall-clock time is 1383.43 ± 18.02 seconds, compared with 1629.37 ± 16.23 seconds for the three default 5.15 runs from week 2. On the mean of the three `kbest` values, turning mitigations off is faster on 36 of 42 tests. The median ratio is 0.81. The logs and the full table are in `week3/mitigations-off/`.

This supports the claim that security mitigations slow these core operations, on this VirtualBox guest and for this one boot parameter. It does not reproduce the paper's 11 separate changes. Figure 1 is still open, because 4.4.302 and 4.15.18 still do not boot here.

---

吴浩 (1240025700) checked the logs already stored in the repository. The check covers the six week 2 CSV files and the three week 3 `mitigations=off` files. It confirms each kernel label, checks that the `kbest` test names and their order match, checks that `cmdline.txt` records `mitigations=off`, and checks that `wallclock.txt` has three times. It also records a SHA-256 fingerprint for each CSV. This is not a new LEBench run. From the repository root:

```bash
python week3/reproducibility_check.py
```

The script is `week3/reproducibility_check.py`. The report is `week3/reproducibility_report.md`.

## Fourth week (11/23-11/29)

范博睿（1240021391）is responsible for this week's work. This week we focused on comparing system call latency between Linux 4.0.5 and Linux 4.15.0-112, using an Ubuntu virtual machine running inside UTM on Apple M3 hardware. We executed and documented this part of the reproduction work. We followed the LEBench workflow from the original SOSP 2019 paper and ran the OS_Eval benchmark on both kernel versions separately. Each kernel produces raw measurement data saved as CSV files, which record test names, kbest latency, average latency, maximum latency and sample counts.

We implemented one supporting Python scripts. `compare4.0vs4.15.py` loads the CSV results from the two kernels, aligns the benchmark tests, extracts kbest latency and calculates the ratio defined as latency_4.15 / latency_4.0.5. A ratio greater than 1 means the operation becomes slower in 4.15, while a ratio below 1 indicates performance improvement. 

From our measured results, all fork-family operations including fork, big fork and huge fork show higher latency on Linux 4.15. This matches the paper’s argument that new security mitigations and additional memory accounting logic introduce runtime overhead. In contrast, thread creation shows a noticeable speedup, and lightweight system calls such as getpid also gain minor latency reduction from kernel-side optimizations. Context switch and socket primitives like send and recv have mixed results.

All related artifacts are organized under `week4/`. This folder includes `reproduction-setup.md` with all shell commands for environment setup and benchmark execution, the comparison table and interpretation in `analysis/comparison_table.md`.

## Our results
| Test Name | Linux 4.0.5 kbest (s) | Linux 4.15.0-112 kbest (s) | Ratio (4.15 / 4.0.5) | Observation |
| --- | --- | --- | --- | --- |
| ref | 0.000000120 | 0.000000050 | 0.417 | Faster in 4.15 |
| cpu | 0.004292636 | 0.004284857 | 0.998 | Almost unchanged |
| getpid | 0.000000170 | 0.000000120 | 0.706 | Faster in 4.15 |
| context switch | 0.000002004 | 0.000002989 | 1.492 | Slower in 4.15 |
| send | 0.000002690 | 0.000002500 | 0.929 | Slightly faster |
| recv | 0.000002410 | 0.000003200 | 1.328 | Slower in 4.15 |
| big send | 0.000005501 | 0.000005342 | 0.971 | Nearly unchanged |
| big recv | 0.000004258 | 0.000004590 | 1.078 | Slightly slower |
| fork | 0.000029205 | 0.000045183 | 1.547 | Clearly slower |
| fork (child) | 0.000046356 | 0.000076054 | 1.641 | Clearly slower |
| thr create | 0.000002274 | 0.000011833 | 5.204 | Much slower |
| thr create (child) | 0.000004899 | 0.000015361 | 3.135 | Much slower |
| big fork | 0.000483440 | 0.000613354 | 1.269 | Slower |
| big fork (child) | 0.000598637 | 0.000638854 | 1.067 | Slightly slower |
| huge fork | 0.001202813 | 0.001641392 | 1.365 | Slower |
| huge fork (child) | 0.001248663 | 0.001733251 | 1.388 | Slower |
| small write | 0.000000571 | 0.000000671 | 1.175 | Slightly slower |
| small read | 0.000000270 | 0.000000280 | 1.037 | Almost same |
| small mmap | 0.000000310 | 0.000000430 | 1.387 | Slower |

> Ratio = latency(4.15) / latency(4.0.5). Ratio > 1 means slower on Linux 4.15; Ratio < 1 means faster on Linux 4.15.

4.15:


<img width="402" height="389" alt="截屏2026-11-26 23 49 04" src="https://github.com/user-attachments/assets/1dadc778-aed5-4912-872a-75d8c4481c93" />
<img width="402" height="445" alt="截屏2026-11-26 23 49 16" src="https://github.com/user-attachments/assets/4b82f772-a112-4ffa-9433-27406f1003a5" />

4.0:

<img width="418" height="403" alt="截屏2026-11-26 23 08 30" src="https://github.com/user-attachments/assets/a7554960-1604-4a2d-9bf2-afd5d3c26fee" />
<img width="396" height="445" alt="截屏2026-11-26 23 53 10" src="https://github.com/user-attachments/assets/b2d3649c-3f48-4f97-9607-1378a64823fb" />



## How to run LEBench on our guest

This experiment runs on an Ubuntu virtual machine hosted by UTM on Apple M3.
We need to boot into the target kernel (4.0.5 or 4.15.0-112) before executing the benchmark.


Check basic environment information
```bash
uname -a
lsb_release -a
gcc --version
```
Clone LEBench and check out the fixed commit
```bash
cd ~
git clone https://github.com/LinuxPerfStudy/LEBench.git
cd LEBench
git checkout 6aa7801a107d26e45eb65c7d827c7ea08059a3d3
export LEBENCH_DIR="$PWD/"
echo "$LEBENCH_DIR"
```

Compile the benchmark program
```bash
make -C TEST_DIR
```
Run OS_Eval for 3 repeated trials
```bash
./TEST_DIR/OS_Eval 0 run1
mv output.run1.csv ~/lebench-run1.csv

./TEST_DIR/OS_Eval 0 run2
mv output.run2.csv ~/lebench-run2.csv

./TEST_DIR/OS_Eval 0 run3
mv output.run3.csv ~/lebench-run3.csv
```
Presenting results &&
Each row in the CSV represents a test—for example, select, small mmap, or context switch.
```bash
ls -l ~/lebench-run*.csv
head -n 40 ~/lebench-run1.csv
```

## Note
`OS_Eval` will crash (segfault) if `LEBENCH_DIR` is not set correctly.
The output CSV file stores test name, kbest latency, average latency, max latency and sample count.
Remember to rename and back up the CSV before running the benchmark again, otherwise the new run will overwrite the old file.

After finishing all 3 runs on one kernel, reboot and switch to the other kernel version, repeat the commands above. 

The LEBench source code is from [https://github.com/LinuxPerfStudy/LEBench](https://github.com/LinuxPerfStudy/LEBench) at commit `6aa7801a107d26e45eb65c7d827c7ea08059a3d3`. 

## Fifth Week(11/30- 12/6)
This week, we conducted ablation experiments to verify the performance impact of two kernel modifications.

1. Disabled the cgroup memory controller and evaluated the **big fork** benchmark. The reproduced result shows **18% faster**, while the original paper reports **21% faster**.
2. Modified the kernel parameter `fault_around_bytes` and evaluated the **big page fault** benchmark. Our reproduction achieves **52% faster**, compared with **62.5% faster** in the original paper.
Both experiments successfully reproduce the performance trend of the paper, with a small gap between our results and the paper’s reported speedup.

| What we changed | Test | Paper | Ours |
| ---- | ---- | ---- | ---- |
| cgroup memory controller off | big fork | 21% faster | 18% faster |
| fault_around_bytes changed | big page fault | 62.5% faster | 52% faster |

## Our results
Lack cgroup:
Original:
<img width="272" height="119" alt="image" src="https://github.com/user-attachments/assets/d80b1064-e5b6-4b4b-826c-a07dc7f65208" />  
Our: <img width="264" height="116" alt="image" src="https://github.com/user-attachments/assets/c1c97303-c239-49d9-9c7e-e2e8f882b4ae" />

Lack fault:
Original:
<img width="350" height="40" alt="image" src="https://github.com/user-attachments/assets/5574674b-f2a0-4615-961f-7ff6e0d87802" />  
Our: <img width="349" height="44" alt="image" src="https://github.com/user-attachments/assets/195111d7-98e5-46a0-80ba-20a79afb54b3" />


## Key takeaways
- Newer Linux kernels do not always deliver better performance. Security patches and new features introduce extra overhead on basic kernel primitives
- Microbenchmark and macrobenchmark complement each other: micro tests locate the exact slowdown, macro tests verify whether the trend holds in real applications
- Reproducing system papers requires careful control of the test environment. Virtualization, CPU frequency scaling and background workloads can bring measurement noise

## Reflection
The reproduction process helped us connect the theory learned in the OS class with real kernel performance evaluation. We also learned how to design reliable benchmark experiments and avoid measurement bias.
