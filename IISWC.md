# Reproducing The Results

## Figure 7

The figure below illustrates the percentage of time spent in data movement latency, PIM kernel execution, and host execution for various architectures.

![Screenshot from 2024-09-24 17-30-12](https://github.com/user-attachments/assets/adec3730-5bab-4dd7-a5b0-30e66df30b52)

To reproduce the bars for benchmarks that do not require host execution, follow these steps (shown for vector addition):

1. Navigate to the directory of your cloned repository:
   ```bash
   cd <PIMeval-PIMbench-dir>
   ```

2. Clean previous builds and compile the project:
   ```bash
   make clean
   make -j
   ```

3. Change to the directory containing the PIM vector addition benchmarks:
   ```bash
   cd <PIMbench/vec-add/PIM/>
   ```

4. Execute the benchmark for Bit-Serial architecture:
   ```bash
   ./vec-add.out -l 2035544320 -c ../../../configs/iiswc/PIMeval_BitSerial_Rank32.cfg
   ```

5. Upon successful execution, the terminal will output statistics similar to the following:

   <img width="651" alt="Screenshot 2024-09-24 at 6 51 34 PM" src="https://github.com/user-attachments/assets/9102bd68-2ac1-4619-a420-af073996b058">

6. Calculate the total runtime and percentages for data copy and PIM kernel execution (highlighted values) from the generated statistics:
   - **Total Runtime**: Add the data copy and PIM kernel times (highlighted): `27.8 ms + 0.014 ms = 27.814 ms`.
   - **Percentage Calculations**:
     - Data Copy: `(27.8 ms / 27.814 ms) * 100 ≈ 99.95%`
     - PIM Kernel: `(0.014 ms / 27.814 ms) * 100 ≈ 0.05%`

7. Repeat steps 4–6 for Fulcrum and Bank-Level architectures by modifying the `-c` parameter:
   - For Fulcrum:  
     ```bash
     ./vec-add.out -l 2035544320 -c ../../../configs/iiswc/PIMeval_Fulcrum_Rank32.cfg
     ```
   - For Bank-Level:  
     ```bash
     ./vec-add.out -l 2035544320 -c ../../../configs/iiswc/PIMeval_Bank_Rank32.cfg
     ```
To reproduce the bars for benchmark requiring host execution, follow these steps (shown for radix sort):

1. Navigate to the directory of your cloned repository:
   ```bash
   cd <PIMeval-PIMbench-dir>
   ```

2. Clean previous builds and compile the project:
   ```bash
   make clean
   make -j
   ```

3. Change to the directory containing the PIM radix sort benchmarks:
   ```bash
   cd <PIMbench/radix-sort/PIM/>
   ```

4. Execute the benchmark for Bit-Serial architecture:
   ```bash
   ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_BitSerial_Rank32.cfg
   ```

5. Upon successful execution, the terminal will output statistics similar to the following:

<img width="702" alt="Screenshot 2024-09-24 at 7 07 13 PM" src="https://github.com/user-attachments/assets/7ab3f288-f101-44a3-a32c-0cef2e0777de">

6. Calculate the total runtime and percentages for data copy, PIM kernel execution and host execution (highlighted values) from the generated statistics:
   - **Total Runtime**: Add the data copy, PIM kernel time and host runtime (highlighted): `1.22 ms + 9.5 ms + 1179.2 ms = 1189.92 ms`.
   - **Percentage Calculations**:
     - Data Copy: `(1.22 ms / 1189.92 ms) * 100 ≈ 0.1%`
     - PIM Kernel: `(9.5 ms / 1189.92 ms) * 100 ≈ 0.8%`
     - Host: `(1179.2 ms / 1189.92 ms) * 100 ≈ 99.1%`

7. Repeat steps 4–6 for Fulcrum and Bank-Level architectures by modifying the `-c` parameter:
   - For Fulcrum:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Fulcrum_Rank32.cfg
     ```
   - For Bank-Level:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Bank_Rank32.cfg
     ```

By following these steps, you will be able to reproduce the figures showing the breakdown of time spent in data movement latency, PIM kernel execution, and host execution.

---

## Figure 9

The figure below shows the speedup of the specific PIM architecture over CPU

![Screenshot from 2024-09-25 20-19-24](https://github.com/user-attachments/assets/f2c1aa07-26ff-4209-b59a-8ac5d09e0672)

### Reproduce yellow bar

To reproduce the yellow bar, as in speed up over CPU with kernel + data movement latency, follow the steps (shown for radix sort):

1. Change to the directory containing the radix sort benchmark:
   ```bash
   cd <PIMbench/radix-sort/PIM/>
   ```

2. Execute the benchmark for Bit-Serial architecture:
   ```bash
   ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_BitSerial_Rank32.cfg
   ```

3. Upon successful execution, the terminal will output statistics similar to the following:

<img width="702" alt="Screenshot 2024-09-24 at 7 07 13 PM" src="https://github.com/user-attachments/assets/7ab3f288-f101-44a3-a32c-0cef2e0777de">

4. Calculate the total runtime (highlighted values) from the generated statistics:
   - **Total Runtime**: Add the data copy, PIM kernel time and host runtime (highlighted): `1.22 ms + 9.5 ms + 1179.2 ms = 1189.92 ms`.

5. Execute the CPU version of radix sort. Details to be found [here](https://github.com/UVA-LavaLab/PIMeval-PIMbench/wiki/Getting-Started#building-cpugpu-versions-of-each-pimbench). Let's assume the run time is 2195.4 ms.

6.  Compute the speedup by dividing the CPU runtime by the total PIM runtime:

   $Speedup = \frac{\text{CPU Execution Time}}{\text{Total PIM Runtime}} = \frac{2195.4\ \text{ms}}{1189.92\ \text{ms}} \approx 1.8 $

This value corresponds to the yellow bar in the figure.

7. Repeat steps 2–6 for Fulcrum and Bank-Level architectures by modifying the `-c` parameter:
   - For Fulcrum:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Fulcrum_Rank32.cfg
     ```
   - For Bank-Level:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Bank_Rank32.cfg
     ```
### Reproduce green bar

To reproduce the green bar, as in speed up over CPU with kernel latency, follow the steps (shown for radix sort):

1. Change to the directory containing the radix sort benchmark:
   ```bash
   cd <PIMbench/radix-sort/PIM/>
   ```

2. Execute the benchmark for Bit-Serial architecture:
   ```bash
   ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_BitSerial_Rank32.cfg
   ```

3. Upon successful execution, the terminal will output statistics similar to the following:

<img width="702" alt="Screenshot 2024-09-24 at 7 07 13 PM" src="https://github.com/user-attachments/assets/7ab3f288-f101-44a3-a32c-0cef2e0777de">

4. Calculate the total runtime (highlighted values) from the generated statistics:
   - **Total Runtime**: Add the PIM kernel time and host runtime (highlighted): `9.5 ms + 1179.2 ms = 1188.7 ms`.

5. Execute the CPU version of radix sort. Details to be found [here](https://github.com/UVA-LavaLab/PIMeval-PIMbench/wiki/Getting-Started#building-cpugpu-versions-of-each-pimbench). Let's assume the run time is 2195.4 ms.

6. Compute the speedup by dividing the CPU runtime by the total PIM runtime:

   $Speedup = \frac{\text{CPU Execution Time}}{\text{Total PIM Runtime}} = \frac{2195.4\ \text{ms}}{1188.7\ \text{ms}} \approx 1.8 $

This value corresponds to the green bar in the figure.

7. Repeat steps 2–6 for Fulcrum and Bank-Level architectures by modifying the `-c` parameter:
   - For Fulcrum:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Fulcrum_Rank32.cfg
     ```
   - For Bank-Level:  
     ```bash
     ./radix-sort.out -n 6710886 -c ../../../configs/iiswc/PIMeval_Bank_Rank32.cfg
     ```

---

