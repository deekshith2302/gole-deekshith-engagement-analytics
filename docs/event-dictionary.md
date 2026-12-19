# Event and Property Dictionary

**Project:** Gole Demo Engagement Analytics    
**Data Used for Analysis:** Synthetic Event Data  
**Tracking Scope:** Seven Gole Demonstrations

## 1. Project Overview

The purpose of this project is to understand how visitors interact with the seven demonstrations of the Gole Number System.

The analysis will focus on five activities:

- Opening a demonstration.
- Performing the first interaction.
- Using an available demo control.
- Visiting supporting documentation.
- Spending time exploring the demonstration.

For this project, synthetic event data will be generated using Python. The generated records will follow the proposed tracking structure and will be used for engagement analysis and dashboard development.

No actual visitor information or personal data will be collected.

## 2. Common Event Properties

Every event will contain a standard set of properties. These fields will help connect related activities and make the dataset easier to analyze.

| Property | Data Type | Description |
|---|---|---|
| event_id | String | Randomly generated ID for each event. |
| event_name | String | Name of the activity being recorded. |
| session_id | String | Random ID assigned when a browsing session begins. |
| demo_id | String | Unique identifier assigned to a demonstration. |
| demo_name | String | Name of the demonstration. |
| event_timestamp | Datetime | Time at which the event occurred, stored in UTC. |
| device_type | Category | Device used to access the demo: Desktop, Mobile, Tablet or Unknown. |
| schema_version | String | Version of the event structure. |

A single session can contain multiple events. The same session ID will be used for all events belonging to that session.

## 3. Event Definitions

Five event types will be considered for the analysis.

### 3.1 demo_view

**Purpose:** To record when someone opens a demonstration successfully.

**When to record:** After the demo page finishes loading successfully.

Additional properties:

| Property | Description |
|---|---|
| page_path | Page location of the demo. |
| demo_category | Category assigned to the demonstration. |
| device_type | Device used to open the page. |

This event will be used to calculate the number of visits received by each demonstration.

### 3.2 first_interaction

**Purpose:** To identify visitors who perform an intentional action after opening a demo.

**When to record:** When the first qualifying interaction takes place during a session for a particular demo.

Additional properties:

| Property | Description |
|---|---|
| interaction_type | Type of action performed. |
| interaction_source | Interface element involved in the action. |
| demo_category | Category of the associated demo. |

Possible interactions include:

- Clicking a button.
- Focusing on an input field.
- Using the keyboard.
- Selecting a tab.
- Scrolling within the demo content.

Automatic animations and background activities will not be treated as user interactions.

Only the first qualifying interaction will be counted for each session and demo.

### 3.3 demo_control_used

**Purpose:** To understand whether visitors use the main interactive features available in a demonstration.

**When to record:** When a qualifying control is activated for the first time within a session and demo.

Additional properties:

| Property | Description |
|---|---|
| control_name | Name of the control used. |
| control_type | Type of control. |
| previous_mode | State before the interaction. |
| new_mode | State after the interaction. |

Examples of possible controls:

- Start/Stop functionality.
- Digital/Analog display selection.
- Timer and stopwatch controls.
- Tracking input changes.
- Other available interactive features.

Actual values entered into input fields will not be stored.

A demo without a qualifying interactive control will not generate an artificial control-usage event.

### 3.4 docs_click

**Purpose:** To measure whether visitors show interest in additional technical information.

**When to record:** When a visitor clicks a documentation link from within a demonstration.

Additional properties:

| Property | Description |
|---|---|
| destination_type | Type of documentation opened. |
| source_location | Location of the documentation link. |
| demo_name | Name of the demo from which the link was selected. |

Possible documentation destinations:

- General documentation.
- npm package documentation.
- Flutter package documentation.
- Knowledge base.

Repeated documentation clicks can be recorded, but funnel calculations will count the session only once at this stage.

### 3.5 demo_time

**Purpose:** To measure the time visitors actively spend exploring a demonstration.

**When to record:** When a visitor leaves the page or the browser tab becomes hidden, with appropriate handling of session timing.

Additional properties:

| Property | Description |
|---|---|
| active_seconds | Total active engagement time in seconds. |
| duration_bucket | Group assigned according to active duration. |
| demo_name | Name of the demonstration. |

The following timing rules will be used:

1. Time will be counted only when the browser tab is visible.
2. Meaningful user activity will reset the inactivity timer.
3. After 60 seconds without qualifying activity, active-time accumulation will stop.
4. When meaningful activity resumes, the timer can start accumulating again.
5. Time spent with the browser tab hidden will not be included.

The inactivity threshold will be configurable during implementation.

## 4. Demo-wise Event Mapping

Different demonstrations provide different types of interaction. The tracking logic should therefore be based on the actual features available in each demo.

| Demo Name | First Interaction | Main Control |
|---|---|---|
| Logistics | Tracking input receives focus. | Tracking number input changes. |
| Speedometer | First accelerator or brake interaction. | Additional driving control. |
| Speedocounter | First settings-field interaction. | Start/Stop button. |
| Gole Time | First interaction with a time tool. | Digital/Analog switch or timer control. |
| Analog & Digital Clock | First intentional interaction with clock content. | N/A unless an interactive control exists. |
| Shopping Bills | First intentional interaction with receipt content. | N/A unless an interactive control exists. |
| Stock Dashboard | First interaction with dashboard content. | Decimal/Gole display switch. |

**Note:** These are proposed tracking conditions. Each demo must be checked before implementation to confirm that the mentioned controls are available.

## 5. Engagement Funnel

The project will use four stages to understand how visitors move from opening a demonstration to exploring its additional resources.

| Funnel Stage | Event | What It Measures |
|---|---|---|
| Visit | demo_view | Number of sessions that opened a demo. |
| First Interaction | first_interaction | Sessions with an intentional interaction. |
| Control Usage | demo_control_used | Sessions that used an available primary control. |
| Documentation Interest | docs_click | Sessions that opened supporting documentation. |

### Funnel Calculation Rules

- Each stage will be counted once per session and demo.
- The combination of `session_id` and `demo_name` will be used for counting.
- Events must occur in chronological order to qualify for sequential funnel progression.
- Repeated events will not increase the distinct session count.
- Demos without qualifying controls will have the control-usage stage marked as N/A.
- Conversion rates will be calculated using the appropriate eligible session population.

## 6. Data Collection Rules

The following conditions will be followed while generating and processing event records.

| Area | Rule |
|---|---|
| Event IDs | Each event must have a unique identifier. |
| Session IDs | One random ID per browsing session. |
| Timestamps | All timestamps must use UTC. |
| Device information | Only approved device categories will be recorded. |
| User interactions | Automatic activities will not count as engagement. |
| Input information | Actual input values must not be collected. |
| Control events | Only controls available in the actual demo will be tracked. |
| Duplicate counting | Funnel stages will be counted once per session and demo. |
| Missing stages | Unavailable stages will be represented as N/A. |

## 7. Privacy Considerations

The project will use synthetic data for its analysis.

The proposed tracking design also follows these privacy considerations:

- Session identifiers will be randomly generated.
- No real visitor identity will be associated with a session.
- Personal information will not be included in event records.
- Actual tracking numbers or other input values will not be stored.
- Only properties required for engagement analysis will be included.

The purpose is to study interaction patterns rather than identify individual visitors.

## 8. Expected Analysis

Once the synthetic dataset is generated, the following metrics will be studied:

1. Total visits received by each demonstration.
2. Percentage of sessions reaching the first-interaction stage.
3. Usage of available demo controls.
4. Interest in technical documentation.
5. Average active engagement duration.
6. Conversion between successive funnel stages.
7. Differences in engagement across device categories.

The results will be presented through Python-based analysis and a Power BI dashboard.

## 9. Implementation Status

The event names, properties and measurement conditions described here represent the proposed tracking design.

The next stage is to implement the synthetic data generator in Python and validate whether the generated records follow these definitions.

Actual website instrumentation and verification of live demo controls are separate implementation activities.