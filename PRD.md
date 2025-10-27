# **Product Requirements Document**

## **Interactive Trigonometric Identity Visualizer: sin(A \+ B)**

### **1. Overview**

This application is an interactive, web-based educational tool designed to provide a step-by-step visual proof of the angle sum formula for sine: sin(A \+ B) \= sin(A)cos(B) \+ cos(A)sin(B).

The core problem this solves is that the geometric proof for this identity is abstract and difficult to follow in a static textbook. By breaking the proof down into discrete, animated steps with synchronized explanations, the tool makes the logic clear, intuitive, and engaging for students.

### **2. Target Audience**

* **Primary:** Middle school (Algebra 2\) and high school (Pre-Calculus/Trigonometry) students who are learning trigonometric identities for the first time.  
* **Secondary:** Educators seeking an interactive tool to demonstrate the proof in a classroom setting.  
* **Tertiary:** Anyone self-studying trigonometry who needs a clearer explanation than a textbook provides.

### **3. User Goals**

* **As a student, I want to...**  
  * Understand *why* the sin(A \+ B) formula is true, not just memorize it.  
  * Follow the geometric construction of the proof one step at a time.  
  * See how the final formula sin(A)cos(B) \+ cos(A)sin(B) is derived from the lengths of the triangles in the diagram.  
  * Be able to go back and review previous steps if I get confused.

### **4. Features & Requirements**

#### **4.1. Core Visualization**

* **FR-4.1.1:** The application must render a p5.js canvas displaying the geometric diagram used for the sin(A \+ B) proof.  
* **FR-4.1.2:** The diagram must be constructed based on a unit circle (hypotenuse OP \= 1).  
* **FR-4.1.3:** A light grey, dashed unit circle must be drawn in the background to provide context for OP \= 1.  
* **FR-4.1.4:** All key points (O, P, Q, R, S, T) must be clearly labeled.  
* **FR-4.1.5:** Angles A and B must be clearly drawn and labeled with colored arcs.  
* **FR-4.1.6:** All right angles in the construction must be marked with a standard right-angle symbol.

#### **4.2. Step-by-Step Navigation**

* **FR-4.2.1:** The proof must be broken down into a logical sequence of discrete steps.  
* **FR-4.2.2:** The user must be able to navigate using "Next" and "Previous" buttons.  
* **FR-4.2.3:** The "Previous" button must be disabled on Step 1.  
* **FR-4.2.4:** The "Next" button must be disabled on the final step.

#### **4.3. Synchronized Explanation**

* **FR-4.3.1:** A dedicated text panel must display a clear, concise explanation for the visual shown in the current step.  
* **FR-4.3.2:** The text and the p5.js visual must update in sync when the user navigates.  
* **FR-4.3.3:** Each step's text must be numbered (e.g., "Step 1: ...").  
* **FR-4.3.4:** Key mathematical terms and geometric components (e.g., sin(A \+ B), PQ, PT \+ RS) must be formatted (e.g., bold) for emphasis.

#### **4.4. Visual Clarity & Clutter Reduction**

* **FR-4.4.1:** Lines in the diagram must be color-coded for clarity:  
  * **Goal:** The PQ line (representing sin(A \+ B)) must be a distinct color (e.g., red).  
  * **Components:** The PT and RS lines must be colored to match their corresponding parts in the formula.  
  * **Helper Lines:** Construction lines (PR, RT) must be a muted, secondary color.  
* **FR-4.4.2:** To reduce cognitive load, complex steps (e.g., Step 11, proving ∠TPR \= A) must use a simplified diagram that shows *only* the relevant points and lines for that specific sub-proof.  
* **FR-4.4.3:** Key triangles (e.g., ΔORS, ΔOPR, ΔPTR) must be highlighted with a transparent fill when they are the focus of an explanation.

#### **4.5. Layout & Technology**

* **FR-4.5.1:** The application must be a single, self-contained HTML file.  
* **FR-4.5.2:** The layout must be responsive and present a clean two-column UI (text on left, visual on right on desktop).  
* **FR-4.5.3:** Styling must be implemented using Tailwind CSS.  
* **FR-4.5.4:** Visualization must be implemented using p5.js.  
* **FR-4.5.5:** Application logic and state (e.g., currentStep) must be managed with vanilla JavaScript.

### **5. Future Enhancements (Out of Scope \- V1)**

* **V2:** Proofs for cos(A \+ B), sin(A \- B), and cos(A \- B).  
* **V2:** Interactive sliders to allow the user to dynamically change the values of angles A and B and see the diagram update in real-time.  
* **V3:** A navigation menu to select from a library of different identity proofs.