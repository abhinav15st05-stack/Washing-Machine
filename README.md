# 🌊 Automatic Washing Machine Control System (Verilog HDL)

## 📌 Introduction
This project implements the control system of an automatic washing machine using a **Finite State Machine (FSM)** written in **Verilog HDL**. Real-life scenarios and mechanical stages—such as closing the door, filling water, adding detergent, washing cycles, draining, and spinning—are mapped to distinct states in the state machine. 

The design is simulated and implemented using **Xilinx ISE 14.7** and includes a comprehensive testbench to observe and verify the working of the machine across various states.

---

## ⚙️ Process Flow & State Diagram

The system operates through a sequence of specific states based on sensor inputs and timeouts. Below is the visual representation of the state machine logic:

```mermaid
stateDiagram-v2
    [*] --> CHECK_DOOR
    
    CHECK_DOOR --> CHECK_DOOR : start = 0 / door_close = 0
    CHECK_DOOR --> FILL_WATER : start = 1 & door_close = 1\n(door_lock = 1)
    
    FILL_WATER --> FILL_WATER : filled = 0\n(fill_valve_on = 1)
    FILL_WATER --> ADD_DETERGENT : filled = 1 & soap_wash = 0\n(fill_valve_on = 0)
    FILL_WATER --> CYCLE : filled = 1 & soap_wash = 1\n(fill_valve_on = 0)
    
    ADD_DETERGENT --> ADD_DETERGENT : detergent_added = 0
    ADD_DETERGENT --> CYCLE : detergent_added = 1
    
    CYCLE --> CYCLE : cycle_timeout = 0\n(motor_on = 1)
    CYCLE --> DRAIN_WATER : cycle_timeout = 1\n(motor_on = 0)
    
    DRAIN_WATER --> DRAIN_WATER : drained = 0\n(drain_valve_on = 1)
    DRAIN_WATER --> FILL_WATER : drained = 1 & water_wash = 0\n(drain_valve_on = 1)
    DRAIN_WATER --> SPIN : drained = 1 & water_wash = 1\n(drain_valve_on = 1)
    
    SPIN --> SPIN : spin_timeout = 0\n(drain_valve_on = 1)
    SPIN --> CHECK_DOOR : spin_timeout = 1\n(done = 1)
```

### 📝 State Descriptions
1. **CHECK_DOOR:** The idle state. Waits for the user to press start and ensures the door is securely closed.
2. **FILL_WATER:** Turns on the water fill valve until the required water level is reached (`filled = 1`).
3. **ADD_DETERGENT:** Waits for the detergent to be dispensed into the machine before proceeding to the wash cycle.
4. **CYCLE:** The main washing state where the motor is turned on. It runs until the `cycle_timeout` signal is triggered.
5. **DRAIN_WATER:** Opens the drain valve to remove dirty soapy water or rinse water. Loops back to `FILL_WATER` for a rinse cycle if needed.
6. **SPIN:** High-speed motor spin to dry the clothes. Once `spin_timeout` is reached, it signals `done = 1` and returns to the initial state.

---

## 🚀 How to Run the Code
1. The main code and testbench are provided in `.v` format.
2. If you want to view the code without an IDE, simply open the `.v` file in any text editor like VS Code or Notepad.
3. To simulate:
   - Import the file into Xilinx ISE or any Verilog simulator (e.g., ModelSim, Vivado).
   - Run the included `new_test` testbench module.
   - Monitor the console output or view the waveform to observe state transitions.

---

## 🔮 Future Scope
- **Hardware Deployment:** The code can be synthesized and implemented directly on an FPGA board to physically demonstrate the FSM logic.
- **Advanced Features:** Future iterations could include different wash modes (e.g., delicate, heavy duty) based on clothing material, temperature control integration, and variable water level settings.

---
