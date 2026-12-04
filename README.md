

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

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

**Conclusion**

# OUTPUT
Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
Let's begin with the first part of your experiment record.
### 1. Aim
To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem related to an Electric Vehicle (EV) prototype using ChatGPT.
### 2. Project Title
Intelligent Battery Monitoring and Early Fault Detection System for a Four-Wheeler Electric Vehicle.
### 3. Problem Statement
Electric vehicles use battery packs as their primary energy source. During operation, batteries may experience overheating, overcharging, over-discharging, abnormal voltage variations and excessive current flow. These conditions can affect battery performance, reduce battery lifespan and cause safety hazards.

The objective is to develop an intelligent battery monitoring system that continuously monitors important battery parameters, identifies abnormal operating conditions and provides early warnings to prevent potential battery failures.
### 4. Selected Engineering Scenario
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/8581c193-cc9c-42c0-9247-966a572223cd" />
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/e51118fc-fec4-4def-90e7-b7d9ae672260" />
<img width="2281" height="1481" alt="image" src="https://github.com/user-attachments/assets/19f37dea-a816-4195-a7c4-c12d0b7d61e2" />
Scenario: Designing a battery monitoring and early fault detection system for a four-wheeler EV prototype.

The system should monitor:
1. Battery voltage.
2. Battery current.
3. Battery temperature.
4. State of Charge (SOC).
5. Abnormal operating conditions.
The system should generate an alert whenever any monitored parameter exceeds its predefined safe operating limits.
### 5. AI Tool Used
- ChatGPT – For generating engineering solutions using different prompting techniques.
### 6. Base Prompt (Naïve Prompt)
The following simple prompt is given to ChatGPT without additional instructions or constraints.
How can we monitor the battery and detect faults in a four-wheeler electric vehicle?
ChatGPT-generated output:

A battery monitoring system can be developed using a Battery Management System (BMS) to monitor the battery's operating conditions.

The system can include:
1. Voltage sensors to measure individual battery cell voltages.
2. Current sensors to monitor charging and discharging current.
3. Temperature sensors to detect battery overheating.
4. A microcontroller to process the sensor readings.
5. An LCD display to show battery parameters.
6. An alert system to notify users when abnormal conditions are detected.
The system can compare the measured values with predefined safety limits and generate warnings when abnormal conditions occur.
### 7. Improved Prompting Techniques
We will use four different techniques to solve the same engineering problem.

##### Technique 1 – Role-Based Prompting
Act as an experienced Electric Vehicle and Battery Management System engineer. Suggest a practical battery monitoring and early fault detection system for a four-wheeler electric vehicle. Explain the required sensors, controller, working principle and fault detection methods. Keep the solution suitable for a student engineering prototype.
##### Technique 2 – Few-Shot Prompting
Develop a battery monitoring system for a four-wheeler EV using the following examples:

Example 1:
If battery temperature exceeds its specified safe limit, generate an overheating warning.

Example 2:
If battery voltage falls below its specified minimum limit, generate a low-voltage warning.

Example 3:
If charging current exceeds its specified maximum limit, generate an overcurrent warning.

Based on these examples, suggest a complete battery monitoring and fault detection system. Include sensors, controller, monitoring parameters and alert mechanisms.
##### Technique 3 – Step-by-Step Prompting
Develop an intelligent battery monitoring system for a four-wheeler EV. Explain the solution in the following stages:

1. Identify the important battery parameters.
2. Select suitable sensors.
3. Select an appropriate microcontroller or BMS.
4. Explain how sensor data is collected and processed.
5. Explain how abnormal battery conditions are detected.
6. Describe the warning and protection mechanisms.

Provide a systematic engineering solution suitable for a student EV prototype.
##### Technique 4 – Constraint-Based Prompting
Design a cost-effective battery monitoring and early fault detection system for a four-wheeler electric vehicle prototype.

Consider the following constraints:

- The system should be affordable for a student project.
- It should monitor voltage, current and temperature.
- It should provide real-time monitoring.
- It should detect overheating, overvoltage, undervoltage and overcurrent.
- It should provide alerts when abnormal conditions occur.
- It should be compatible with an appropriate battery management system.

Suggest suitable components, system architecture, working principle and implementation steps. Avoid unnecessary complexity.
### 8. Comparison and Evaluation Table
| Prompting Technique | Relevance | Technical Depth | Clarity | Feasibility |
|---------------------|-----------|-----------------|---------|-------------|
| Naive Prompting     | Medium    | Low             | High    | Medium      |
| Role-Based Prompting| High      | High            | High    | High        |
| Few-Shot Prompting  | High      | Medium          | High    | High        |
| Step-by-Step Prompting | High   | High            | High    | High        |
| Constraint-Based Prompting | High | High          | High    | High        |
### 9. Analysis and Observations
1. The naïve prompt generated a general explanation but did not provide sufficient implementation details.
2. Role-based prompting generated a more technically relevant response by assigning ChatGPT an engineering expert role.
3. Few-shot prompting helped ChatGPT understand the expected fault detection behaviour through examples.
4. Step-by-step prompting produced a systematic explanation covering the different stages of system development.
5. Constraint-based prompting generated a practical solution by considering cost, available components and prototype requirements.
Observation: The quality of ChatGPT's response depends significantly on how clearly the problem and expected output are described. Improved prompts generally provide more relevant and detailed solutions than simple prompts.
### 10. Final Selected Prompting Technique
Selected: Constraint-based prompting
Constraint-based prompting is selected because it considers practical engineering requirements such as affordability, component availability, monitoring capabilities and implementation feasibility.
### 11. Refined Final Prompt
Act as an Electric Vehicle Battery Management System design engineer. Develop a practical and cost-effective intelligent battery monitoring and early fault detection system for a four-wheeler EV prototype.

The system must monitor battery voltage, current, temperature and State of Charge. It must identify abnormal conditions such as overvoltage, undervoltage, overcurrent and overheating.

Explain the complete system architecture, suitable sensors, controller, data acquisition process, fault detection logic, alert mechanism and protection methods.

Also provide a component list, implementation procedure and important safety considerations. Ensure that the proposed solution is technically feasible, compatible with the selected battery chemistry and suitable for a student engineering prototype. Do not invent battery safety limits; explain how they should be obtained from the battery manufacturer's specifications.
### 12. Engineering Validation
The proposed solution can be validated using the following methods:
Parameter	Validation method
Voltage	Compare sensor readings with a calibrated multimeter
Current	Compare readings with a suitable current meter
Temperature	Compare readings with a calibrated thermometer
SOC	Compare estimated SOC with the BMS reading
Fault detection	Simulate safe test conditions within manufacturer limits
Alert system	Verify that warnings activate under defined test conditions
Safety note: The proposed system should work alongside a properly rated BMS. ChatGPT-generated recommendations must be checked against battery manufacturer specifications before implementation. Never deliberately create overcharge, overcurrent or overheating conditions during testing.
### 14. Conclusion
The experiment demonstrates that prompt structure significantly influences the quality of AI-generated engineering solutions. Providing clear instructions, technical context, examples and practical constraints helps generate more relevant, detailed and feasible responses. Therefore, selecting an appropriate prompting technique is important when using AI tools for engineering problem-solving.
Important for your submission: The above is a complete draft, but the generated outputs and comparison ratings are illustrative responses and preliminary evaluations. For a genuine experimental record, run each prompt separately in ChatGPT, save the actual responses or screenshots, and update the comparison table based on those results.
# RESULT: The prompt for the above said problem executed successfully
