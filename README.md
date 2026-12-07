

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Name: Mohana Priya D

## Reg No.: 212225230182

## Date: 07.12.2026

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

## 1. Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

## 2. Objective

1. To understand and implement different prompting techniques.
2. To generate AI-based solutions for a selected engineering problem.
3. To compare AI-generated responses using different prompting techniques.
4. To evaluate responses based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.
5. To identify the most effective prompting technique for solving engineering problems.

## 3. Experiment Overview

In this experiment, an engineering problem is selected from a mini project or final-year project. The same problem is given to different AI systems using various prompting techniques. The generated responses are compared based on their quality, accuracy, completeness, and usefulness.

The experiment helps students understand how changing the prompt structure influences the quality of AI-generated solutions.

## 4. Selected Project

**Project Title:** AI-Based Smart Traffic Management System

### Problem Statement

Traditional traffic management systems use fixed-time traffic signals, which can cause traffic congestion and unnecessary waiting time. The proposed AI-based system uses cameras and artificial intelligence to detect vehicle density and automatically adjust traffic signal timings to improve traffic flow.

## 5. Selected Engineering Scenario

**Scenario:** Vehicle Detection and Traffic Density Analysis

The system identifies the number of vehicles on a road and classifies traffic density as Low, Medium, or High. Based on the traffic density, the system can suggest appropriate signal timing.

## 6. Base Prompt (Naïve Prompt)

**Prompt:**

```text
Explain how an AI-based smart traffic management
system works.
```

**ChatGPT Output:**

An AI-based smart traffic management system uses cameras and sensors to monitor vehicles on roads. It detects traffic density and adjusts signal timings to reduce congestion.

**Claude Output:**

An AI-based smart traffic management system uses artificial intelligence, cameras, and sensors to monitor traffic conditions. It identifies vehicles, analyses traffic density, and helps control traffic signals dynamically. This system can reduce waiting time and improve road traffic flow.

## 7. Improved Prompts Using Different Prompting Techniques

### Technique 1: Zero-shot Prompting

**Prompt:**

```text
Explain how an AI-based smart traffic management
system detects vehicles and controls traffic signals.

Describe its working process without providing examples.
```

**ChatGPT Output:**

The system captures road images using cameras, detects vehicles using an AI model, calculates traffic density, and adjusts traffic signal timings automatically.

**Claude Output:**

An AI-based smart traffic management system collects traffic information through cameras and sensors. Computer vision techniques identify vehicles, while the system calculates traffic density. Based on the detected traffic conditions, signal timings are adjusted to improve traffic movement.

### Technique 2: Few-shot Prompting

**Prompt:**

```text
Example 1:
Vehicle Count: 5
Traffic Density: Low

Example 2:
Vehicle Count: 15
Traffic Density: Medium

Example 3:
Vehicle Count: 25
Traffic Density: High

Now classify the following vehicle counts:

Vehicle Count: 20
Vehicle Count: 8
Vehicle Count: 30

Provide the traffic density for each.
```

**ChatGPT Output:**

| Vehicle Count | Traffic Density |
|---|---|
| 20 | High |
| 8 | Low |
| 30 | High |

**Claude Output:**

| Vehicle Count | Traffic Density |
|---|---|
| 20 | High |
| 8 | Low |
| 30 | High |

### Technique 3: Persona Pattern

**Prompt:**

```text
Act as an experienced AI engineer.

Design an AI-based smart traffic management system
that detects vehicles and controls traffic signals.

Explain the required components, technologies,
and working process.
```

**ChatGPT Output:**

An AI engineer would recommend using cameras, Python, OpenCV, a vehicle detection model, and a microcontroller. The system captures traffic images, detects vehicles, calculates density, and controls traffic signals based on traffic conditions.

**Claude Output:**

As an AI engineer, I recommend a system consisting of traffic cameras, image-processing software, a vehicle detection model, and a traffic signal controller. The camera captures real-time images, the AI model identifies vehicles, and the processing unit estimates traffic density. The controller then adjusts signal timings based on traffic demand. Technologies such as Python, OpenCV, and YOLO can be considered for implementation.

### Technique 4: Chain of Thought Prompting

**Prompt:**

```text
Analyze the following traffic situation step by step.

Vehicle Count at Junction A: 35
Vehicle Count at Junction B: 10

Determine which junction should receive higher
traffic priority.

Explain the factors considered and provide
the final recommendation.
```

**ChatGPT Output:**

1. Junction A has 35 vehicles.
2. Junction B has 10 vehicles.
3. Junction A has higher traffic density.
4. Junction A should receive higher priority.

Final Recommendation: Give higher signal priority to Junction A.

**Claude Output:**

The vehicle count at Junction A is significantly higher than at Junction B. This indicates that Junction A may experience greater congestion and longer waiting times. Therefore, Junction A should receive higher priority.

However, signal allocation should also consider queue length, waiting time, pedestrian crossings, emergency vehicles, and minimum and maximum signal durations.

### Technique 5: Graph Prompting

**Prompt:**

```text
Represent an AI-based smart traffic management
system as a directed graph.

Include the following nodes:
Traffic Camera, Image Processing, AI Model,
Traffic Density Analysis, Signal Controller,
Traffic Signal.

Show the connections between all components.
```

**ChatGPT Output:**

```text
Traffic Camera
      |
      v
Image Processing
      |
      v
    AI Model
      |
      v
Traffic Density Analysis
      |
      v
Signal Controller
      |
      v
 Traffic Signal
```

**Claude Output:**

The system can be represented as a directed workflow:

- Traffic Camera -> Image Processing
- Image Processing -> AI Model
- AI Model -> Traffic Density Analysis
- Traffic Density Analysis -> Signal Controller
- Signal Controller -> Traffic Signal

The graph represents how traffic information moves from image collection to automatic signal control.

## 8. Comparative Evaluation Table

| Prompting Technique | ChatGPT Output | Claude Output |
|---|---|---|
| Base Prompt | Short and simple explanation | Longer and more descriptive explanation |
| Zero-shot | Concise working process | Detailed working process |
| Few-shot | Table-based classification | Table-based classification |
| Persona Pattern | Short expert-based explanation | Detailed expert-based explanation |
| Chain of Thought | Brief step-by-step explanation | Detailed explanation with additional factors |
| Graph Prompting | Used visual/structured representation | Explained connections using text without an image |

## 9. Overall AI Tool Comparison

| Evaluation Criteria | ChatGPT | Claude |
|---|---|---|
| Response Length | Short and concise | Long and detailed |
| Explanation | Simple and direct | Elaborate and descriptive |
| Visual Representation | Used images in some outputs | Mostly text-based outputs |
| Formatting | Structured and easy to read | Detailed and descriptive |
| Reasoning | Brief explanations | More detailed explanations |
| Readability | Easy to understand | Informative and descriptive |

## 10. Evaluation Based on Quality

| Evaluation Criteria | ChatGPT (5) | Claude (5) |
|---|---:|---:|
| Relevance | 5 | 5 |
| Accuracy | 4 | 4 |
| Completeness | 4 | 5 |
| Clarity | 5 | 4 |
| Feasibility | 4 | 5 |
| Usefulness | 4 | 5 |
| **Total** | **26/30** | **28/30** |

## 11. Analysis and Observations

1. The base prompt generated a general explanation of the smart traffic management system.
2. Zero-shot prompting provided a direct solution without requiring examples.
3. Few-shot prompting generated structured outputs based on the given examples.
4. Persona prompting generated responses from an AI engineer's perspective.
5. Chain of Thought prompting provided step-by-step problem analysis.
6. Graph prompting represented the system workflow through connected components.
7. ChatGPT generally produced shorter and more concise responses.
8. Claude generally produced longer and more detailed text-based responses.
9. Improved prompts helped generate more relevant and structured answers compared to the base prompt.

## 12. Final Selected Prompting Technique

**Selected Technique: Chain of Thought Prompting**

Chain of Thought prompting was selected because it helps analyse traffic conditions systematically and provides a logical explanation for traffic signal priority decisions.

## 13. Refined / Final Prompt

```text
Act as an experienced AI traffic management engineer.

Design an AI-based smart traffic management system
that detects vehicles and controls traffic signals
based on traffic density.

Consider the following requirements:

1. Capture real-time traffic images using cameras.
2. Detect vehicles using computer vision.
3. Calculate traffic density at each junction.
4. Prioritize junctions based on traffic conditions.
5. Suggest suitable traffic signal timings.

Provide the system architecture, algorithm,
flowchart description, and a basic Python
implementation.

Also explain the testing procedure and
practical limitations of the proposed system.
```

## 14. Engineering Validation

The generated solutions can be validated using the following methods:

1. Verify whether the proposed system can identify vehicles correctly.
2. Check whether traffic density classification is accurate.
3. Test the algorithm using different vehicle counts.
4. Verify whether signal priority decisions are reasonable.
5. Check the feasibility of the suggested hardware and software components.
6. Identify limitations such as poor lighting, camera errors, and overlapping vehicles.

**Sample Test Cases:**

| Test Case | Vehicle Count | Expected Density |
|---|---:|---|
| 1 | 5 | Low |
| 2 | 15 | Medium |
| 3 | 25 | High |
| 4 | 8 | Low |
| 5 | 30 | High |

## 15. Result

Different prompting techniques were implemented using the AI-based Smart Traffic Management System as the engineering case study. ChatGPT and Claude responses were compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

The experiment demonstrated that improved prompt structures produce more focused and informative responses than basic prompts. Chain of Thought prompting was selected as the most suitable technique for analysing traffic conditions and generating systematic engineering solutions.

The prompt for the above said problem executed successfully
