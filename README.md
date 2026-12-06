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

All related artifacts are organized under `week4/`. This folder includes `reproduction-setup.md` with all shell commands for environment setup and benchmark execution, the comparison table and interpretation in `analysis/comparison_table.md`. You can also find our screenshot in it.

## Our results
> kbest mean ± sample standard deviation, unit: second (s)
> Kernels: Linux 3.0.0-12-generic, Linux 4.0.5, Linux 4.15.0，we run each version three times
> N/A = test result not available
> ## Calculation Method
1. We run LEBench **three independent times** on each kernel version.
2. For each run, we extract the `kbest` latency value reported by LEBench.
   - LEBench's kbest filter picks stable, low-noise measurements by checking adjacent values within a 5% tolerance, to avoid background workload interference.
3. **Mean**: arithmetic average of the three kbest values.
4. **Standard deviation**: sample standard deviation (divide by `n-1`, unbiased estimator for small sample size, n = 3).
5. Missing entries (N/A / —) mean we did not capture those test outputs in our experiment.

| Test Operation | Linux 3.0.0-12-generic | Linux 4.0.5 | Linux 4.15.0 |
|---|---|---|---|
| ref | 1.000e-9 ± 0.000e-9 | 8.700e-8 ± 2.900e-8 | 1.000e-9 ± 0.000e-9 |
| cpu | 1.000e-9 ± 0.000e-9 | 3.109e-3 ± 1.025e-3 | 1.000e-9 ± 0.000e-9 |
| getpid | 3.333e-9 ± 0.577e-9 | 1.230e-7 ± 4.000e-8 | 3.333e-9 ± 0.577e-9 |
| context switch | 1.254e-6 ± 0.033e-6 | 1.708e-6 ± 0.256e-6 | 1.254e-6 ± 0.033e-6 |
| send | 5.333e-7 ± 0.001e-7 | 2.300e-7 ± 3.400e-8 | 5.333e-7 ± 0.001e-7 |
| recv | 2.748e-6 ± 0.032e-6 | 2.100e-7 ± 2.700e-8 | 2.748e-6 ± 0.032e-6 |
| big send | 1.204e-6 ± 0.048e-6 | 4.798e-6 ± 0.624e-6 | 1.204e-6 ± 0.048e-6 |
| big recv | 3.137e-6 ± 0.012e-6 | 3.374e-6 ± 0.810e-6 | 3.137e-6 ± 0.012e-6 |
| fork parent | 7.669e-5 ± 0.550e-5 | 2.607e-5 ± 0.272e-5 | 7.669e-5 ± 0.550e-5 |
| fork child | 0.000e-9 ± 0.000e-9 | 4.166e-5 ± 0.414e-5 | 0.000e-9 ± 0.000e-9 |
| thr create | 9.775e-6 ± 0.293e-6 | — | 9.775e-6 ± 0.293e-6 |
| thr create parent | — | 1.981e-6 ± 0.256e-6 | — |
| thr create child | — | 4.216e-6 ± 0.601e-6 | — |
| big fork parent | N/A | 4.213e-4 ± 5.889e-5 | N/A |
| big fork child | N/A | 4.915e-4 ± 1.036e-4 | N/A |
| huge fork parent | N/A | 9.562e-4 ± 2.138e-4 | N/A |
| huge fork child | N/A | 1.017e-3 ± 2.020e-4 | N/A |
| small write | N/A | 4.910e-7 ± 6.900e-8 | N/A |
| small read | N/A | 2.300e-7 ± 3.500e-8 | N/A |
| small mmap | N/A | 2.700e-7 ± 3.500e-8 | N/A |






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
This week, we conducted ablation experiments to verify the performance impact of three kernel modifications.

1. Disabled the cgroup memory controller and evaluated the **big fork** benchmark. The reproduced result shows **18% faster**, while the original paper reports **21% faster**.
2. Modified the kernel parameter `fault_around_bytes` and evaluated the **big page fault** benchmark. Our reproduction achieves **52% faster**, compared with **62.5% faster** in the original paper.
Both experiments successfully reproduce the performance trend of the paper, with a small gap between our results and the paper’s reported speedup.
3. We also run our result three times and modify the week4/ screenshot, and the table in README.md.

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
