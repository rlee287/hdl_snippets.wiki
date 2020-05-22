Trace using ZipCPU's AXIMM2S and AXIS2MM (as a reference):

![ILAdata_zipcpu_ref](https://user-images.githubusercontent.com/14067959/82588923-48d79b80-9b50-11ea-896c-eeecb5c0ae43.png)

Trace using Xilinx's AXI DMA core (end of the trace is a steady state for the stream signals):

![ILAdata_xilinx_broken](https://user-images.githubusercontent.com/14067959/82589199-a23fca80-9b50-11ea-9a32-c2d53066c632.png)

Both DMA systems were set up as `MM2S -> axis_squarer.vhd -> S2MM`, and both indicated a status of idle through the control interface at the end.

Configuration for ZipCPU's MM2S:

```verilog
parameter	C_AXI_ADDR_WIDTH = 32,
parameter	C_AXI_DATA_WIDTH = 32,
parameter	C_AXI_ID_WIDTH = 1,
parameter [0:0]	OPT_UNALIGNED = 1'b0,
parameter [0:0]	OPT_TLAST = 1'b1, // Was 0
parameter [7:0]	ABORT_KEY = 8'h6d,
parameter	LGFIFO = 9,
parameter	LGLEN  = 20,
parameter	AXI_ID = 0
```

Configuration for ZipCPU's S2MM:

```verilog
parameter	C_AXI_ADDR_WIDTH = 32,
parameter	C_AXI_DATA_WIDTH = 32,
parameter	C_AXI_ID_WIDTH = 1,
parameter	C_AXIS_TUSER_WIDTH = 0,
parameter [0:0]	OPT_TLAST_SYNC = 1,
parameter [0:0]	OPT_TREADY_WHILE_IDLE = 0, // Was 1
parameter [7:0]	ABORT_KEY = 8'h26,
parameter	LGFIFO = 9,
parameter	LGLEN  = C_AXI_ADDR_WIDTH-1,
parameter [C_AXI_ID_WIDTH-1:0]	AXI_ID = 0,
```

Configuration for Xilinx's DMA:

![xilinx_dma_config](https://user-images.githubusercontent.com/14067959/82590102-f7301080-9b51-11ea-8fa6-181b42ec275c.png)

`axis_squarer.vhd` (which would more accurately be called `axis_inverter`):

```vhdl
----------------------------------------------------------------------------------
-- Company: 
-- Engineer: 
-- 
-- Create Date: 04/08/2020 11:41:37 AM
-- Design Name: 
-- Module Name: axis_squarer - Behavioral
-- Project Name: 
-- Target Devices: 
-- Tool Versions: 
-- Description: 
-- 
-- Dependencies: 
-- 
-- Revision:
-- Revision 0.01 - File Created
-- Additional Comments:
-- 
----------------------------------------------------------------------------------


library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Uncomment the following library declaration if using
-- arithmetic functions with Signed or Unsigned values
use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx leaf cells in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity axis_squarer is
    Port ( clk : in STD_LOGIC;
           aresetn : in STD_LOGIC;
           s_axis_tdata : in STD_LOGIC_VECTOR (31 downto 0);
           s_axis_tlast : in STD_LOGIC;
           s_axis_tvalid : in STD_LOGIC;
           s_axis_tready : out STD_LOGIC;
           
           m_axis_tdata : out STD_LOGIC_VECTOR (31 downto 0);
           m_axis_tlast : out STD_LOGIC;
           m_axis_tvalid : out STD_LOGIC;
           m_axis_tready : in STD_LOGIC);
end axis_squarer;

architecture Behavioral of axis_squarer is
    signal idle_counter: UNSIGNED(7 downto 0) := (others => '0');
    signal counter_start_long: UNSIGNED(3 downto 0) := (others => '0');
    type FSM_STATES is (IDLE, TX_RESULT, LONG_COMPUTATION);
    signal fsm: FSM_STATES := IDLE;
begin
    fsm_main: process(clk) is
    begin
        if rising_edge(clk) then
            if aresetn = '0' then
                fsm <= IDLE;
                -- Reset stuff added below in response to fv
                m_axis_tlast <= '0';
                counter_start_long <= (others => '0');
                idle_counter <= (others => '0');
            else
                case fsm is
                when IDLE =>
                    -- Wait for input valid, then put data onto output bus
                    if s_axis_tvalid = '1' then
                        m_axis_tdata <= not s_axis_tdata;
                        if s_axis_tlast = '1' or counter_start_long = 7 then
                            m_axis_tlast <= '1';
                        else
                            m_axis_tlast <= '0';
                        end if;
                        fsm <= TX_RESULT;
                    end if;
                when TX_RESULT =>
                    -- Wait for output ready
                    -- Do 8 fast returns before a single slow return
                    if m_axis_tready = '1' then
                        m_axis_tlast <= '0';
                        counter_start_long <= counter_start_long+1;
                        if counter_start_long = 7 then
                            fsm <= LONG_COMPUTATION;
                            counter_start_long <= (others => '0');
                        else
                            fsm <= IDLE;
                        end if;
                    end if;
                when LONG_COMPUTATION =>
                    -- Wait for 16 cycles
                    -- In actuality a longer computation goes here but simplify by reducing it to a wait
                    idle_counter <= idle_counter + 1;
                    if idle_counter = 15 then
                        idle_counter <= (others => '0');
                        fsm <= IDLE;
                    end if;
                end case;
            end if;
        end if;
    end process;
    
    fsm_axis_handshake_outputs: process(fsm,aresetn) is
    begin
        case fsm is
            when IDLE =>
                s_axis_tready <= aresetn; -- Ready when not reset
                m_axis_tvalid <= '0';
            when TX_RESULT =>
                s_axis_tready <= '0';
                m_axis_tvalid <= '1';
            when LONG_COMPUTATION =>
                s_axis_tready <= '0';
                m_axis_tvalid <= '0';
        end case;
    end process;
end Behavioral;
```

Microblaze C code to drive the DMAs:

```c
#include <stdio.h>
#include "xparameters.h"
#include "xil_cache.h"
#include "xintc.h"
#include "xaxidma.h"

#define XIL_MM2S_BRAM_ADDR XPAR_XIL_DMA_BRAM_AXI_BRAM_CTRL_XIL_MM2S_MB_S_AXI_BASEADDR
#define XIL_S2MM_BRAM_ADDR XPAR_XIL_DMA_BRAM_AXI_BRAM_CTRL_XIL_S2MM_MB_S_AXI_BASEADDR

#define ZIP_MM2S_BRAM_ADDR XPAR_ZIP_DMA_BRAM_AXI_BRAM_CTRL_ZIP_MM2S_MB_S_AXI_BASEADDR
#define ZIP_S2MM_BRAM_ADDR XPAR_ZIP_DMA_BRAM_AXI_BRAM_CTRL_ZIP_S2MM_MB_S_AXI_BASEADDR

#define ZIP_MM2S_BASE XPAR_AXIMM2S_0_BASEADDR
#define ZIP_S2MM_BASE XPAR_AXIS2MM_0_BASEADDR

void xilinx_dma_test(u16 transfer_length, u32 addr_offset)
{
    //XIntc intc;
    XAxiDma axiDMA;
    XAxiDma_Config *CfgPtr;
    u32 transfer_bytes=transfer_length*sizeof(u32);

    CfgPtr = XAxiDma_LookupConfig(XPAR_AXIDMA_0_DEVICE_ID);
    if (!CfgPtr) {
        xil_printf("XAxiDma_LookupConfig failed\r\n");
        return;
    }

    int Status = XAxiDma_CfgInitialize(&axiDMA, CfgPtr);
    if (Status != XST_SUCCESS) {
        xil_printf("XAxiDma_CfgInitialize failed\r\n");
        return;
    }
    volatile u32* tx_array=(u32*)(XIL_MM2S_BRAM_ADDR+addr_offset);
    volatile u32* rx_array=(u32*)(XIL_S2MM_BRAM_ADDR+addr_offset);
    memset(rx_array,0,transfer_length);
    for (u16 i=0; i<transfer_length; i++) {
        tx_array[i]=i;
    }
    xil_printf("Sending %d bytes [",transfer_bytes);
    for (u16 i=0; i<transfer_length; i++) {
        xil_printf("%x ",tx_array[i]);
    }
    xil_printf("]\r\n");
    u16 total_received=0;
    // Start the transfer
    XAxiDma_SimpleTransfer(&axiDMA, rx_array, transfer_bytes, XAXIDMA_DEVICE_TO_DMA);
    XAxiDma_SimpleTransfer(&axiDMA, tx_array, transfer_bytes, XAXIDMA_DMA_TO_DEVICE);
    u16 recv_transfer_counter = 1;
    while (1) {
        while (XAxiDma_Busy(&axiDMA, XAXIDMA_DEVICE_TO_DMA));
        xil_printf("Rx status once RX pause is %08x\r\n",
                XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_RX_OFFSET,XAXIDMA_SR_OFFSET));
        xil_printf("Tx status once TX pause is %08x\r\n",
                XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_TX_OFFSET,XAXIDMA_SR_OFFSET));
        // Length read in
        u32 transmitted=XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_TX_OFFSET,XAXIDMA_BUFFLEN_OFFSET);
        xil_printf("Transmitted %ld bytes\r\n",transmitted);
        u32 received=XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_RX_OFFSET,XAXIDMA_BUFFLEN_OFFSET);
        xil_printf("Received %ld bytes [",received);
        for (u16 i=0; i<received/sizeof(u32); i++) {
            xil_printf("%x ",rx_array[i]);
        }
        xil_printf("]\r\n");
        total_received+=received;
        if (!XAxiDma_Busy(&axiDMA, XAXIDMA_DEVICE_TO_DMA)
            && !XAxiDma_Busy(&axiDMA, XAXIDMA_DMA_TO_DEVICE)) {
            break;
        }
        XAxiDma_SimpleTransfer(&axiDMA, rx_array+total_received, transfer_bytes, XAXIDMA_DEVICE_TO_DMA);
        recv_transfer_counter++;
    }
    xil_printf("Rx status once done is %08x\r\n",
            XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_RX_OFFSET,XAXIDMA_SR_OFFSET));
    xil_printf("Tx status once done is %08x\r\n",
            XAxiDma_ReadReg(axiDMA.RegBase+XAXIDMA_TX_OFFSET,XAXIDMA_SR_OFFSET));
    xil_printf("Total received count is %ld\r\n",total_received);
    xil_printf("Receive counter is %ld\r\n",recv_transfer_counter);
}

void zip_dma_test(u16 transfer_length, u32 addr_offset) {
    u32 transfer_bytes=transfer_length*sizeof(u32);
    volatile u32* tx_array=(u32*)(ZIP_MM2S_BRAM_ADDR+addr_offset);
    volatile u32* rx_array=(u32*)(ZIP_S2MM_BRAM_ADDR+addr_offset);
    memset(rx_array,0,transfer_length);
    for (u16 i=0; i<transfer_length; i++) {
        tx_array[i]=i;
    }
    xil_printf("Sending %d bytes [",transfer_bytes);
    for (u16 i=0; i<transfer_length; i++) {
        xil_printf("%x ",tx_array[i]);
    }
    xil_printf("]\r\n");

    /* Clarification from ZipCPU:
     * Address 8-c should be the source address for both mm2s and dma (mm2mm)
     * Address 10-14 should be the destination address for both s2mm and dma
     * Address 18-1c should be the length for all three.
     */
    // Set up addresses where transaction will take place
    Xil_Out32(ZIP_MM2S_BASE+0x08,ZIP_MM2S_BRAM_ADDR+addr_offset);;
    Xil_Out32(ZIP_S2MM_BASE+0x10,ZIP_S2MM_BRAM_ADDR+addr_offset);
    // Set up lengths for transaction
    Xil_Out32(ZIP_MM2S_BASE+0x18,transfer_bytes);
    Xil_Out32(ZIP_S2MM_BASE+0x18,transfer_bytes);

    xil_printf("MM2S Status before begin is %08x\r\n",Xil_In32(ZIP_MM2S_BASE));
    xil_printf("S2MM Status before begin is %08x\r\n",Xil_In32(ZIP_S2MM_BASE));
    // Start transactions
    Xil_Out32(ZIP_S2MM_BASE,0xc0000000);
    Xil_Out32(ZIP_MM2S_BASE,0xc0000000);

    xil_printf("MM2S Status after begin is %08x\r\n",Xil_In32(ZIP_MM2S_BASE));
    xil_printf("S2MM Status after begin is %08x\r\n",Xil_In32(ZIP_S2MM_BASE));

    while ((Xil_In32(ZIP_S2MM_BASE) & 0x80000000)
            || (Xil_In32(ZIP_MM2S_BASE) & 0x80000000)) {}

    xil_printf("MM2S Status at end is %08x\r\n",Xil_In32(ZIP_MM2S_BASE));
    xil_printf("S2MM Status at end is %08x\r\n",Xil_In32(ZIP_S2MM_BASE));

    u32 bytes_received = Xil_In32(ZIP_S2MM_BASE+0x18);

    xil_printf("Received %d bytes [",bytes_received);
    for (u16 i=0; i<bytes_received/sizeof(u32); i++) {
        xil_printf("%x ",rx_array[i]);
    }
    xil_printf("]\r\n");
}

int main()
{
    xil_printf("---Running DMA with Xilinx core (Trial 1)---\r\n");
    xilinx_dma_test(32,0);
    xil_printf("---Running DMA with ZipCPU core (Trial 2)---\r\n");
    zip_dma_test(32,0);
}
```

Code output when run:

```
---Running DMA with Xilinx core (Trial 1)---                                    
Sending 128 bytes [0 1 2 3 4 5 6 7 8 9 A B C D E F 10 11 12 13 14 15 16 17 18 19
 1A 1B 1C 1D 1E 1F ]                                                            
Rx status once RX pause is 00001002                                             
Tx status once TX pause is 00001002                                             
Transmitted 128 bytes                                                           
Received 32 bytes [FFFFFFFF FFFFFFFE FFFFFFFD FFFFFFFC FFFFFFFB FFFFFFFA FFFFFFF
9 FFFFFFF8 ]                                                                    
Rx status once done is 00001002                                                 
Tx status once done is 00001002                                                 
Total received count is 32                                                      
Receive counter is 1                                                            
---Running DMA with ZipCPU core (Trial 2)---                                    
Sending 128 bytes [0 1 2 3 4 5 6 7 8 9 A B C D E F 10 11 12 13 14 15 16 17 18 19
 1A 1B 1C 1D 1E 1F ]                                                            
MM2S Status before begin is 00090000                                            
S2MM Status before begin is 00090000                                            
MM2S Status after begin is 80090000                                             
S2MM Status after begin is 20090000                                             
MM2S Status at end is 20090000                                                  
S2MM Status at end is 20090000                                                  
Received 128 bytes [FFFFFFFF FFFFFFFE FFFFFFFD FFFFFFFC FFFFFFFB FFFFFFFA FFFFFF
F9 FFFFFFF8 FFFFFFF7 FFFFFFF6 FFFFFFF5 FFFFFFF4 FFFFFFF3 FFFFFFF2 FFFFFFF1 FFFFF
FF0 FFFFFFEF FFFFFFEE FFFFFFED FFFFFFEC FFFFFFEB FFFFFFEA FFFFFFE9 FFFFFFE8 FFFF
FFE7 FFFFFFE6 FFFFFFE5 FFFFFFE4 FFFFFFE3 FFFFFFE2 FFFFFFE1 FFFFFFE0 ]
```

Update: If the added `TLAST` signalling is disabled by replacing

```
if s_axis_tlast = '1' or counter_start_long = 7 then
```

with

```
if s_axis_tlast = '1' or (counter_start_long = 7 and insert_tlast) --insert_tlast is boolean false
```

then Xilinx's DMA core works properly:

![ILAdata_xilinx_working_nolast](https://user-images.githubusercontent.com/14067959/82598791-074eec80-9b60-11ea-9858-71fe4c9c10d3.png)

```
---Running DMA with Xilinx core (Trial 1)---
Sending 128 bytes [0 1 2 3 4 5 6 7 8 9 A B C D E F 10 11 12 13 14 15 16 17 18 19
 1A 1B 1C 1D 1E 1F ]
Rx status once RX pause is 00001002
Tx status once TX pause is 00001002
Transmitted 128 bytes
Received 128 bytes [FFFFFFFF FFFFFFFE FFFFFFFD FFFFFFFC FFFFFFFB FFFFFFFA FFFFFF
F9 FFFFFFF8 FFFFFFF7 FFFFFFF6 FFFFFFF5 FFFFFFF4 FFFFFFF3 FFFFFFF2 FFFFFFF1 FFFFF
FF0 FFFFFFEF FFFFFFEE FFFFFFED FFFFFFEC FFFFFFEB FFFFFFEA FFFFFFE9 FFFFFFE8 FFFF
FFE7 FFFFFFE6 FFFFFFE5 FFFFFFE4 FFFFFFE3 FFFFFFE2 FFFFFFE1 FFFFFFE0 ]
Rx status once done is 00001002
Tx status once done is 00001002
Total received count is 128
Receive counter is 1
---Running DMA with ZipCPU core (Trial 2)---                                    
Sending 128 bytes [0 1 2 3 4 5 6 7 8 9 A B C D E F 10 11 12 13 14 15 16 17 18 19
 1A 1B 1C 1D 1E 1F ]                                                            
MM2S Status before begin is 00090000                                            
S2MM Status before begin is 00090000                                            
MM2S Status after begin is 80090000                                             
S2MM Status after begin is 20090000                                             
MM2S Status at end is 20090000                                                  
S2MM Status at end is 20090000                                                  
Received 128 bytes [FFFFFFFF FFFFFFFE FFFFFFFD FFFFFFFC FFFFFFFB FFFFFFFA FFFFFF
F9 FFFFFFF8 FFFFFFF7 FFFFFFF6 FFFFFFF5 FFFFFFF4 FFFFFFF3 FFFFFFF2 FFFFFFF1 FFFFF
FF0 FFFFFFEF FFFFFFEE FFFFFFED FFFFFFEC FFFFFFEB FFFFFFEA FFFFFFE9 FFFFFFE8 FFFF
FFE7 FFFFFFE6 FFFFFFE5 FFFFFFE4 FFFFFFE3 FFFFFFE2 FFFFFFE1 FFFFFFE0 ]
```

Update 2: The discussion at https://twitter.com/zipcpu/status/1263548602242211840 about this indicates that the TLAST behavior is intentional. The last 4 samples read in seem to also be intentional behavior. Nevertheless, I maintain that the MM2S status indication of IDLE when, in fact, it did not send all of its data, is still a bug, even if the rest can be labelled as "intended behavior".