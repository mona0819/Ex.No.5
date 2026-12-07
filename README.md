

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Name: Mohana Priya D

## Reg No.: 212225230182

## Date: 07.12.2026

## 1. Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

## 2. Procedure

1. Select an engineering problem from a mini project or final-year project.
2. Identify the main problem and define the project objectives.
3. Use a prompt to perform requirement analysis and identify hardware and software requirements.
4. Generate the system architecture using an appropriate prompt.
5. Develop an algorithm to solve the identified problem.
6. Generate a flowchart to represent the system workflow.
7. Use a prompt to generate Python code based on the designed algorithm.
8. Test the generated code using different test cases.
9. Generate project documentation using a final prompt.
10. Evaluate the generated outputs and understand how prompt chaining connects multiple tasks.

## 3. Selected Project

**AI-Based Smart Traffic Management System**

## 4. Prompt Chain Implementation

### Step 1: Problem Identification

**Prompt:**

```text
Identify the major problems in traditional traffic
management systems and explain how an AI-based
smart traffic management system can solve them.
```

**Output:**

Traditional traffic systems face problems such as traffic congestion, signal delays, and inefficient vehicle management. An AI-based system can use cameras and sensors to monitor traffic and adjust signal timings automatically.

### Step 2: Requirement Analysis

**Prompt:**

```text
Act as a system analyst. Analyze the requirements
for an AI-based smart traffic management system.

List the hardware and software requirements.
```

**Output:**

- Hardware: Cameras, sensors, computer, traffic lights.
- Software: Python, OpenCV, Machine Learning.
- Functional Requirement: Vehicle detection and automatic signal control.
- Non-functional Requirement: Accuracy, reliability, and fast response.

### Step 3: System Architecture

**Prompt:**

```text
Design the system architecture for an AI-based
smart traffic management system.

Include input devices, processing unit,
AI model, and output devices.
```

**Output:**

```text
Traffic Cameras and Sensors
          |
          v
    Processing Unit
          |
          v
     Image Processing
          |
          v
  AI Model for Vehicle Detection
          |
          v
  Traffic Density Analysis
          |
          v
 Automatic Traffic Signal Control
```

### Step 4: Algorithm Design

**Prompt:**

```text
Develop an algorithm for an AI-based smart
traffic management system.

Consider vehicle detection, traffic density
calculation, and signal timing.
```

**Output:**

1. Start the system.
2. Capture traffic images using cameras.
3. Detect vehicles using an AI model.
4. Calculate traffic density.
5. Assign signal priority based on traffic density.
6. Adjust traffic signal timing.
7. Repeat the process continuously.
8. Stop.

### Step 5: Flowchart

**Prompt:**

```text
Create a flowchart for an AI-based smart
traffic management system.

Include vehicle detection, traffic density
calculation, and automatic signal control.
```

**Output:**

```text
       START
          |
          v
 Capture Traffic Images
          |
          v
   Detect Vehicles
          |
          v
Calculate Traffic Density
          |
          v
 Adjust Signal Timing
          |
          v
   Repeat Process
```

### Step 6: Python Code

**Prompt:**

```text
Write a simple Python program to classify traffic
density based on the number of detected vehicles.

If vehicles are greater than 20, classify as High.
If vehicles are between 10 and 20, classify as Medium.
Otherwise, classify as Low.
```

**Output:**

```python
vehicles = int(input("Enter vehicle count: "))

if vehicles > 20:
    print("Traffic Density: High")
elif vehicles >= 10:
    print("Traffic Density: Medium")
else:
    print("Traffic Density: Low")
```

### Step 7: Testing

**Prompt:**

```text
Test the traffic density classification program
using different vehicle counts.

Provide test cases and expected outputs.
```

**Output:**

| Test Case | Vehicle Count | Expected Output |
|---|---:|---|
| 1 | 25 | High |
| 2 | 15 | Medium |
| 3 | 5 | Low |
| 4 | 20 | Medium |
| 5 | 0 | Low |

### Step 8: Documentation

**Prompt:**

```text
Prepare project documentation for an AI-based
smart traffic management system.

Include introduction, objectives, requirements,
system architecture, algorithm, implementation,
testing, and conclusion.
```

**Output:**

The AI-based Smart Traffic Management System is designed to reduce traffic congestion using artificial intelligence. It detects vehicles, calculates traffic density, and adjusts traffic signals automatically. The system aims to improve traffic flow and reduce waiting time.

## 5. Prompt Chaining Sequence

| Step | Development Stage | Purpose |
|---|---|---|
| 1 | Problem Identification | Identify the engineering problem |
| 2 | Requirement Analysis | Identify hardware and software requirements |
| 3 | System Architecture | Design the system structure |
| 4 | Algorithm Design | Develop the step-by-step procedure |
| 5 | Flowchart | Represent the workflow visually |
| 6 | Python Code | Generate the program |
| 7 | Testing | Verify the program using test cases |
| 8 | Documentation | Prepare project documentation |

## 6. Result

The AI-based Smart Traffic Management System was developed conceptually using multiple chained prompts. The experiment demonstrated how prompt chaining connects different development stages, from problem identification to testing and documentation, to solve an engineering problem systematically.

