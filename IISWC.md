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

3. Change to the directory containing the PIM vector addition benchmarks:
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
