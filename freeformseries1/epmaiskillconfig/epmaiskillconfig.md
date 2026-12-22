# Build a FreeForm application with EPM AI Skills
## Introduction
In this lab, you will use Oracle EPM Agent Skills to turn a short FreeForm design into a reviewed application specification. You will not change the **Scratch** application created in the previous lab. Lab 5 continues with **Scratch**.
Estimated Lab Time: 25 minutes

### About EPM AI Skills
Platform Skills support the application lifecycle, from a requirements document to a reviewed specification. The three Modeler skills create Custom Planning and FreeForm applications and their supported artifacts: cubes, dimensions, members, member formulas, forms, dashboards, substitution variables, and user variables. See [Platform Skills](https://docs.oracle.com/en/cloud/saas/enterprise-performance-management-common/epmai/platform_skills.html).
* **Modeler Standardize Spec** converts the design into an immutable specification, a Word document, and a Decision Audit. It does not connect to EPM Cloud.
* **Modeler App Builder** provisions that reviewed specification, exports an existing application specification, or edits one supported component. A standardization request does not authorize provisioning.
* **Modeler Design Report** records the observed application design after provisioning.
An environment holds one Planning application. This workshop environment already contains **Scratch**, so this lab stops after you review the Decision Audit. Provisioning the specification is the step you run later, on an environment that has no application.

### Objectives
In this lab, you will:
* Read a short FreeForm design for an application named **FinPlan**.
* Run Modeler Standardize Spec and produce the specification, the Word document, and the Decision Audit.
* Review the audit and confirm that the supplied calculation script is carried as written, and that a calculation described only in a sentence remains a review note.

### Prerequisites
This lab assumes you have:
* An Oracle EPM Enterprise Cloud subscription
* Service administrator rights to the instance used in the earlier labs
* The EPM Agent Skills package for the current release, opened in an agent that can read the skills
* Python 3.12 available for the Standardize Spec setup


## Task 1: Read the FreeForm design

1. Copy the design below into a text file named `FinPlan-design.md`. This file is the only input for this lab.

    ```text
    FreeForm application: FinPlan

    Description: A quarterly revenue plan for one product line.

    Application type: FreeForm

    Cube: RevCube, BSO

    Dimensions and members:
    - Account
      - Revenue
      - Units
      - Price
    - Entity
      - Corp
        - East
        - West
    - Period
      - Q1
        - Jan
        - Feb
        - Mar
    - Scenario
      - Actual
      - Plan

    Form: Revenue Plan
    - Cube: RevCube
    - Point of view: Scenario = Plan, Entity = East
    - Columns: Jan, Feb, Mar
    - Rows: Revenue, Units, Price

    Calculation, script supplied:
    Rule name: Set Revenue
    Cube: RevCube
    Script:
    Revenue = Units * Price;

    Calculation, description only:
    Spread the Plan revenue for Corp evenly across East and West.
    ```

2. Leave the **Scratch** application from Lab 3 as it is. This design is a separate example. It is not loaded into **Scratch**.

## Task 2: Standardize the design

1. Download the skills from the same EPM environment you used in the earlier labs.

    1. Sign in to the environment.
    2. On the Home page, click your user name, and then click **Downloads**.
    3. Next to **EPM AI Skills**, click **Download** and save the zip file.

    The download is available after an application exists. **Scratch**, created in Lab 3, meets that requirement. For import steps, see [Downloading and Installing EPM Agent Skills](https://docs.oracle.com/en/cloud/saas/enterprise-performance-management-common/cgsad/downloading_and_installing_epm_ai_skills.html).

2. Import that zip into an AI assistant your organization allows. Oracle has tested these skills with Claude, Claude Code, ChatGPT, and Codex. Keep the folders inside the zip intact. If the assistant cannot accept the whole zip, upload the zip in the chat and ask it to use the skills in that conversation.

3. In the same chat, upload `FinPlan-design.md` and send this request:

    ```text
    Standardize my selected requirements document for a FreeForm application and return the specification JSON, Word document, and Decision Audit without provisioning.
    ```

4. Wait until the assistant returns three files: the specification JSON, the Word document, and the Decision Audit. Leave those files unchanged.

## Task 3: Review the Decision Audit

1. Open the Decision Audit and confirm these four results:

    * The specification names **FinPlan**, FreeForm, and the **RevCube** BSO cube.
    * **Set Revenue** contains `Revenue = Units * Price;` as written in the design.
    * The sentence about spreading Plan revenue has no script under it.
    * **Scratch** is unchanged, and no new application was created.

2. For a closer look, compare the audit with `FinPlan-design.md`. Account, Entity, Period, and Scenario should list the same members, and **Revenue Plan** should show Scenario Plan, Entity East, columns Jan through Mar, and rows Revenue, Units, and Price.

3. The earlier labs built and optimized **Scratch**. This lab leaves that application as it is. App Builder can provision the **FinPlan** specification later, on an environment that has no Planning application. After that provision finishes, Design Report records the observed design.

## Acknowledgements

* **Author** - Vatsal Gaonkar, Partner, Grant Thornton Advisors LLC
* **Last Updated By/Date** - Vatsal Gaonkar, December 2026