# Shift-Register-Design-in-Verilog
/* * Project: Shift Register Design (SIPO and PISO)
 * [span_2](start_span)Objective: Design a 4-bit shift register demonstrating data storage and shifting operations[span_2](end_span).
 * [span_3](start_span)Tools: Verilog for design, ModelSim for simulation[span_3](end_span).
 */

[span_4](start_span)// 1. Serial-In/Parallel-Out (SIPO) Shift Register[span_4](end_span)
module sipo_shift_register (
    input wire clk,
    input wire reset,
    input wire serial_in,
    output reg [3:0] parallel_out
);
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            parallel_out <= 4'b0000;
        end else begin
            [span_5](start_span)// Implements shift-left operation[span_5](end_span)
            parallel_out <= {parallel_out[2:0], serial_in};
        end
    end
endmodule

[span_6](start_span)// 2. Parallel-In/Serial-Out (PISO) Shift Register[span_6](end_span)
module piso_shift_register (
    input wire clk,
    input wire reset,
    input wire load,         // High to load parallel data, low to shift
    input wire [3:0] parallel_in,
    output wire serial_out
);
    reg [3:0] shift_reg;
    assign serial_out = shift_reg[3]; // Output MSB

    always @(posedge clk or posedge reset) begin
        if (reset) begin
            shift_reg <= 4'b0000;
        end else if (load) begin
            shift_reg <= parallel_in; [span_7](start_span)// Parallel-in operation[span_7](end_span)
        end else begin
            [span_8](start_span)// Implements shift-left operation[span_8](end_span)
            shift_reg <= {shift_reg[2:0], 1'b0};
        end
    end
endmodule

[span_9](start_span)// 3. Unified Testbench for Simulation[span_9](end_span)
module tb_shift_registers;
    reg clk;
    reg reset;
    reg serial_in;
    reg load;
    reg [3:0] parallel_in;
    
    wire [3:0] sipo_out;
    wire piso_serial_out;

    // Instantiate SIPO
    sipo_shift_register sipo_inst (
        .clk(clk), .reset(reset), .serial_in(serial_in), .parallel_out(sipo_out)
    );

    // Instantiate PISO
    piso_shift_register piso_inst (
        .clk(clk), .reset(reset), .load(load), .parallel_in(parallel_in), .serial_out(piso_serial_out)
    );

    // Clock generation
    always #5 clk = ~clk;

    initial begin
        // Initialize signals
        clk = 0; reset = 1; serial_in = 0; load = 0; parallel_in = 4'b1101;
        #10 reset = 0;

        [span_10](start_span)// Simulate SIPO shifting bits[span_10](end_span)
        #10 serial_in = 1;
        #10 serial_in = 1;
        #10 serial_in = 0;
        #10 serial_in = 1;

        [span_11](start_span)// Simulate PISO load and shift operations[span_11](end_span)
        #10 load = 1; // Load 1101
        #10 load = 0; // Begin shifting out
        
        #50 $finish;
    end
endmodule
