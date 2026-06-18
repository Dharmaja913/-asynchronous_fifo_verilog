INTRODUCTION

What is an Asynchronous FIFO?

An Asynchronous FIFO (First-In First-Out) is a memory buffer used to transfer data between two circuits that operate on different clock domains. It uses separate clocks for writing and reading data:
	
	Write Clock (clk_wr) → Used to write data into the FIFO.
	Read Clock (clk_rd) → Used to read data from the FIFO.
Data is read in the same order in which it was written (First-In First-Out). Since the write and read clocks are independent, special techniques such as Gray-code pointers and double-flop synchronizers are used to avoid metastability and ensure reliable data transfer.

Consider two modules:

Module A (100 MHz) ----> Module B (50 MHz)

Module A generates data faster than Module B can consume it. Directly connecting them may cause data loss or synchronization issues.

An Asynchronous FIFO acts as a buffer:

Module A --> Async FIFO --> Module B

This allows both modules to work at their own clock frequencies safely.

FIFO ARCHITECTURE

<img width="1115" height="646" alt="image" src="https://github.com/user-attachments/assets/16c26e8f-0893-4825-8afd-ae91e71c0ff3" /> 


Signals in Asynchronous FIFO

Input Signals



clk_wr  	-	Write clock used for write operations

clk_rd  	-	Read clock used for read operations

rst_wr  	-	Reset signal for write clock domain

rst_rd          -	Reset signal for read clock domain

wr              -	Write enable signal

rd	        -	Read enable signal

data_in		-	Data input to FIFO


Output Signals



data_out	-	Data read from FIFO

full		-	Indicates FIFO is full

empty		-	Indicates FIFO is empty



Internal Signals



wr_ptr_bin	-	Binary write pointer

rd_ptr_bin	-	Binary read pointer

wr_ptr_gray	-	Gray-coded write pointer

rd_ptr_gray	-	Gray-coded read pointer

wr_ptr_gray_sync   -	Write pointer synchronized to read clock domain

rd_ptr_gray_sync   -	Read pointer synchronized to write clock domain

fifo_mem   	-	FIFO memory array

wr_ptr_bin_next	  -	Next write pointer value

rd_ptr_bin_next	   -	Next read pointer value



1) Empty Logic 

The empty flag is asserted when the read pointer equals the write pointer, meaning there is no data available to read.

empty = (rd_ptr_gray == wr_ptr_gray_sync);

Condition:

empty = 1 → FIFO is empty
empty = 0 → FIFO contains data

2) Full Logic

The full flag is asserted when the next write pointer reaches the read pointer, indicating that all FIFO locations are occupied.

full = (wr_ptr_gray_next ==
       {~rd_ptr_gray_sync[MSB:MSB-1],
         rd_ptr_gray_sync[MSB-2:0]});

Condition:

full = 1 → FIFO is full
full = 0 → Space is available

3) Write Pointer

The write pointer indicates the location where the next data will be written into the FIFO memory. It increments whenever a valid write operation occurs (wr = 1) and the FIFO is not full.

4) Read Pointer

The read pointer indicates the location from which the next data will be read. It increments whenever a valid read operation occurs (rd = 1) and the FIFO is not empty.

TRANSCRIPT WINDOW

<img width="1137" height="552" alt="Screenshot 2026-06-18 154301" src="https://github.com/user-attachments/assets/97565303-8a1e-417d-84b4-cdb2459c72a4" />

WAVEFORM

<img width="1752" height="312" alt="Screenshot 2026-06-18 154327" src="https://github.com/user-attachments/assets/e274b78c-d5ef-4faf-a02e-29f20750e735" />


