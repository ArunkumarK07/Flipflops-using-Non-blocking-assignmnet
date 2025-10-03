# EXPERIMENT 3B: Simulation of All Flip-Flops using Non Blocking Statement

## AIM
To design and simulate basic flip-flops (SR, D, JK, and T) using **Non blocking statements** in Verilog HDL, and verify their functionality through simulation in Vivado 2023.1.

## APPARATUS REQUIRED
- Vivado 2023.1
- Computer with HDL Simulator

## DESCRIPTION
Flip-flops are the basic memory elements in sequential circuits.  
In this experiment, different types of flip-flops (SR, D, JK, T) are modeled using **behavioral modeling** with **Non blocking assignment (`<=`)** inside the `always` block.  
Non Blocking assignments execute sequentially in the given order, which makes it easier to describe simple synchronous circuits.

## PROCEDURE
1. Open **Vivado 2023.1**.  
2. Create a **New RTL Project** (e.g., `FlipFlop_Simulation`).  
3. Add Verilog source files for each flip-flop (SR, D, JK, T).  
4. Add a testbench file to verify all flip-flops.  
5. Run **Behavioral Simulation**.  
6. Observe waveforms of inputs and outputs for each flip-flop.  
7. Verify that outputs match the truth table.  
8. Save results and capture simulation screenshots.

---

## VERILOG CODE

### SR Flip-Flop (Non Blocking)
```verilog
module sr_ff (
    input wire S, R, clk,
    output reg Q
);
    always @(posedge clk) begin
        // Use non-blocking assignments for sequential logic
        case ({S, R})
            2'b00: Q <= Q;
            2'b01: Q <= 1'b0;
            2'b10: Q <= 1'b1;
            2'b11: Q <= 1'bx;
        endcase
    end
endmodule
```
### SR Flip-Flop Test bench 
```verilog
module sr_ff_tb;
    reg S, R, clk;
    wire Q;
    sr_ff uut (
        .S(S), 
        .R(R), 
        .clk(clk), 
        .Q(Q)
    );
    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end
    initial begin
        S = 0; R = 0;
        #10;
        S = 0; R = 1;
        #10;
        S = 0; R = 0;
        #10;
        S = 1; R = 0;
        #10;
        S = 0; R = 0;
        #10;
        S = 1; R = 1;
        #10;
        $finish;
    end
endmodule


```
#### SIMULATION OUTPUT

![WhatsApp Image 2025-10-03 at 10 42 05_16470027](https://github.com/user-attachments/assets/d03dba7e-c3cc-47ad-a3a8-14fefa8674f1)

---

### JK Flip-Flop (Non Blocking)
```verilog
module jk_ff (
    input wire J, K, clk,
    output reg Q
);
    initial Q = 1'b0;

    always @(posedge clk) begin
        case ({J, K})
            2'b00: Q <= Q;      
            2'b01: Q <= 1'b0;   
            2'b10: Q <= 1'b1;   
            2'b11: Q <= ~Q;     
        endcase
    end
endmodule
```
### JK Flip-Flop Test bench 
```verilog

module jk_ff_tb;
    reg J, K, clk;
    wire Q;

    jk_ff uut (
        .J(J), 
        .K(K), 
        .clk(clk), 
        .Q(Q)
    );

    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end

    initial begin
        J = 1; K = 0; 
        #10;
        J = 0; K = 0;
        #10;
        J = 0; K = 1; 
        #10;
        J = 1; K = 1;
        #10;
        J = 1; K = 1;
        #10;
        $finish;
    end
endmodule

```
#### SIMULATION OUTPUT

![WhatsApp Image 2025-10-03 at 10 54 42_5efacfe2](https://github.com/user-attachments/assets/0d0be947-04cb-4209-91fe-cf3ef3c4aeee)

---
### D Flip-Flop (Non Blocking)
```verilog
module d_ff (
    input wire d, clk,
    output reg Q
);
    always @(posedge clk) begin
        Q <= d;
    end
endmodule
```
### D Flip-Flop Test bench 
```verilog
module d_ff_tb;
    reg d, clk;
    wire Q;

    d_ff uut (
        .d(d), 
        .clk(clk), 
        .Q(Q)
    );

    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end

    initial begin
        d = 0;
        #10;
        d = 1;
        #10;
        d = 0;
        #10;
        d = 1;
        #10;
        $finish;
    end
endmodule


```

#### SIMULATION OUTPUT

![WhatsApp Image 2025-10-03 at 11 00 02_e5d407d2](https://github.com/user-attachments/assets/37380cfd-6f8a-4a1a-9277-3f856218e916)

---
### T Flip-Flop (Non Blocking)
```verilog
module t_ff (
    input wire T, clk,
    output reg Q
);
    initial Q = 1'b0;

    
    always @(posedge clk) begin
        if (T == 1)
            Q <= ~Q;
        else
            Q <= Q;
    end
endmodule
```
### T Flip-Flop Test bench 
```verilog

module t_ff_tb;
    reg T, clk;
    wire Q;

    t_ff uut (
        .T(T), 
        .clk(clk), 
        .Q(Q)
    );

    initial begin
        clk = 0;
        forever #5 clk = ~clk;
    end

    initial begin
        T = 0; 
        #10;
        T = 1; 
        #10;
        T = 1; 
        #10;
        T = 0; 
        #10;
        $finish;
    end
endmodule

```

#### SIMULATION OUTPUT

![WhatsApp Image 2025-10-03 at 11 06 39_d9ad9271](https://github.com/user-attachments/assets/d663b09d-fb42-4581-869b-532b3f656b6c)


---

### RESULT

All flip-flops (SR, D, JK, T) were successfully designed and simulated using non-blocking statements in Verilog HDL. The simulation waveforms observed in Vivado confirmed that the outputs matched the expected truth table values for each flip-flop, demonstrating correct synchronous sequential behavior, including set, reset, hold, and toggle operations.
