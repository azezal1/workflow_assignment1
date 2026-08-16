# Workflow Assignment 1

**Student Name:** Garv Kaushik  
**Registration No:** RA2411003010096  
**Section:** B1  

---

## Overview

This repository contains **BPMN 2.0 process models** for three organizational workflows, built using **Camunda Modeler 5.49**. Each workflow demonstrates proper use of BPMN elements including Start Events, Tasks, Exclusive Gateways, Sequence Flows, and End Events.

---

## Scenarios

### 1. Employee Leave Approval Process

![Employee Leave Approval Process](images/scenario1-leave-approval.png)

**Description:**

The process starts when an employee submits a leave request through the HR system. The HR system first checks the employee's available leave balance. An exclusive gateway then evaluates the result. If the employee has insufficient leave balance, the system sends an insufficient-balance notification to the employee, and the process ends.

If sufficient leave balance is available, the request is forwarded to the manager for review and approval. A second exclusive gateway evaluates the manager's decision. If the manager approves the request, the HR system updates the employee's leave balance and sends an approval notification to the employee before the process ends. If the manager rejects the request, the system sends a rejection notification to the employee, and the process ends. Thus, the process has three possible outcomes and three corresponding end events: insufficient balance, manager approval, and manager rejection.

**BPMN Elements:**
- 1 Start Event
- 7 Tasks
- 2 Exclusive Gateways
- 3 End Events

**Process File:** `EmployeeLeaveApproval.bpmn`

---

### 2. Online Purchase Order Processing

![Online Purchase Order Processing](images/scenario2-purchase-order.png)

**Description:**

The process starts when a customer places an order through the online shopping system. The system first checks the availability of the requested product. An exclusive gateway evaluates the availability status. If the product is unavailable, the system sends an out-of-stock notification to the customer, and the process ends.

If the product is available, the order proceeds to payment processing. A second exclusive gateway evaluates whether the payment was successful. If the payment fails, the system sends a payment failure notification to the customer, and the process ends. If the payment is successful, the system confirms the order, prepares the product for shipment, and then ships the order. After shipment, the system sends a shipping confirmation to the customer, completing the process. Thus, the workflow contains multiple paths based on product availability and payment status, with three possible end outcomes.

**BPMN Elements:**
- 1 Start Event
- 9 Tasks
- 2 Exclusive Gateways
- 3 End Events

**Process File:** `OnlinePurchaseOrderProcessing.bpmn`

---

### 3. IT Service Request Process

![IT Service Request Process](images/scenario3-it-service-request.png)

**Description:**

The process starts when an employee reports an IT problem and submits a support request. The IT help desk registers the request and then checks the severity of the problem. An exclusive gateway evaluates the severity: low-severity issues are assigned to a regular support technician, while high-severity issues are assigned to a senior technician. After the appropriate technician is assigned, both paths merge back into a single flow before the technician investigates the problem.

A second exclusive gateway then determines whether the issue can be resolved internally. If it can be resolved, the technician fixes the problem. If it cannot be resolved internally, the issue is escalated to an external service provider for further assistance. Both resolution paths then merge before the help desk updates the request status. Finally, the employee receives a resolution notification, and the process reaches its end event. This workflow demonstrates alternative paths based on problem severity and resolution capability, while ensuring all paths eventually converge into the final notification process.

**BPMN Elements:**
- 1 Start Event
- 10 Tasks
- 2 Exclusive Gateways
- 1 End Event

**Process File:** `ITServiceRequest.bpmn`

---

## Repository Files

| Scenario | BPMN Model File | Diagram Image |
|----------|----------------|---------------|
| Employee Leave Approval | `EmployeeLeaveApproval.bpmn` | `images/scenario1-leave-approval.png` |
| Online Purchase Order | `OnlinePurchaseOrderProcessing.bpmn` | `images/scenario2-purchase-order.png` |
| IT Service Request | `ITServiceRequest.bpmn` | `images/scenario3-it-service-request.png` |

---

## How to Open the BPMN Files

### Requirements
- **Camunda Modeler** version 5.x or later
- Download from: https://camunda.com/download/modeler/

### Steps
1. Download and install Camunda Modeler
2. Launch the application
3. Click **File → Open**
4. Select any `.bpmn` file from this repository
5. View and explore the process diagram

### Alternative: Online Viewer
You can also view BPMN files online at:
- https://demo.bpmn.io/

Simply drag and drop any `.bpmn` file to view the diagram.

---

## BPMN Element Reference

| Element | Symbol | Description |
|---------|--------|-------------|
| **Start Event** | ○ (thin circle) | Marks the beginning of a process |
| **Task** | ▭ (rounded rectangle) | Represents a unit of work or activity |
| **Exclusive Gateway** | ◇ (diamond) | Decision point with exactly one outgoing path |
| **Sequence Flow** | → (arrow) | Shows the order of activities |
| **End Event** | ⊙ (thick circle) | Marks the completion of a process |

---

## Process Summary

### Overall Statistics
- **Total Processes:** 3
- **Total Tasks:** 26 (7 + 9 + 10)
- **Total Gateways:** 6 (2 per process)
- **Total End Events:** 7 (3 + 3 + 1)
- **BPMN Version:** 2.0
- **Tool Used:** Camunda Modeler 5.49

### Complexity Overview
| Process | Tasks | Decision Points | Possible Paths | Complexity |
|---------|-------|----------------|----------------|------------|
| Leave Approval | 7 | 2 | 3 | Medium |
| Purchase Order | 9 | 2 | 3 | Medium |
| IT Service Request | 10 | 2 | 4 | Medium-High |

---

## Project Structure

```
workflow_assignment/
├── images/
│   ├── scenario1-leave-approval.png
│   ├── scenario2-purchase-order.png
│   └── scenario3-it-service-request.png
├── EmployeeLeaveApproval.bpmn
├── OnlinePurchaseOrderProcessing.bpmn
├── ITServiceRequest.bpmn
└── README.md
```

---

## How to Generate Diagram Images

To create the PNG images for each scenario:

1. Open the `.bpmn` file in Camunda Modeler
2. Click **File → Export as Image**
3. Choose **PNG** format
4. Save the file to the `images/` folder with the corresponding name:
   - `scenario1-leave-approval.png`
   - `scenario2-purchase-order.png`
   - `scenario3-it-service-request.png`

---

## Validation

All three BPMN models have been validated for:
- Correct BPMN 2.0 syntax
- Proper use of Start and End Events
- Logical gateway conditions
- Complete sequence flows
- All paths reach an End Event
- No disconnected elements

---

## Author

**Garv Kaushik**  
Registration No: RA2411003010096  
Section: B1  

Workflow Automation - Assignment 1  
Date: August 16, 2026

---

## License

This project is submitted as part of academic coursework.
