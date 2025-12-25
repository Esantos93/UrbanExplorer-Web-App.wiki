## Protocol Information: Goal, Methodology and Target Group

### Session Goal 

To validate the **efficiency of the refined application flows** and the accuracy of the mapping logic.
### Target Group

Cultural tourists interested in history and architecture who require efficient tools to organize their trips.
### Methodology: The Think Aloud Method

- **Methodology:** **Think Aloud Method**. The participant will narrate their expectations and frustrations while performing tasks to capture qualitative insights on the new architecture. The developers present at the test take notes of everything expressed by the participant.

- **Explanation for the User:** "Throughout this session, I will ask you to perform a few tasks. As you navigate the app, please **vocalize everything** you are thinking, feeling, or expecting. Tell me _why_ you are clicking something, _what_ you expect to happen next, and _if_ anything confuses you. This helps me understand your thought process, not test your ability."
    
- **Reminder for the Developer (You):** Focus on observing **why** the user is doing something, not just _what_ they are doing. This method provides richer qualitative data.

## Test Execution

### 1. Introduction (5 min)

- **Welcome & Context:** Explain the purpose of the session and how it is going to be conducted (See [the Think Aloud Method description](###methodology-the-think-aloud-method)) and introduce the different sections of the evaluation test.
### 2. Task for Formative Evaluation

Ask the user to perform the following tasks. The categories **Action** and **Question** are to be communicated to the user. The **Key Insight** is just for the tester only.

**Task 1: Advanced Search & Category Filtering**

- **Action**: "Search for 'Paris' as a location. Then, select the 'Tourism' and 'Entertainment' categories to filter the results."
- **Question**: "Was it clear how to refine your search using the specific categories provided?"
- **Key Insight (Efficiency)**: Does the user understand that the search combines typing the text query in the input bar with the selection of specific category icons?

**Task 2: Navigation Fluidity (The 'Navigate' Fix)**

- **Action**: "Pick one result and click 'Navigate' to see it on the map. Then, pick a different one and navigate to it immediately."
- **Question**: "Did the map movement feel natural when switching between specific places?"
- **Key Insight (User Control)**: Does the map camera move precisely between points without resetting to a general view? (Validating the transition logic).

**Task 3: Granular Feedback (Cultural Fact AI)**

- **Action**: "Save 4 places to your favorites. Go to the Saved List and request a 'Cultural Fact'. Observe the loading process."
- **Question**: "While the fact was loading, could you tell for sure which place was being researched?"
- **Key Insight (System Status)**: Is it clear that only that specific card is loading? Does the screen scroll automatically to the new information?

**Task 4: Route Management**

- **Action**: "Add two places to your route. Then, remove one of them and check if the map updates correctly."
- **Key Insight (User Control & Freedom)**: Can the user undo actions easily within the routing system?

## Post-Task System Performance Review

- **Flow Critique**: "Was there any step (searching with categories, routing) that felt confusing or required too many clicks?"
    
- **Creative Improvement**: "What unique feature would make this app indispensable for your travels?"
    
- **Overall Satisfaction**: Scale of 1 to 10 (Targeting "Very good user satisfaction") + User comments.

## User Test

You might find the results of the test in [Formative Stage ‐ Test Results](https://gits-15.sys.kth.se/iprog-students/cfranze-ebrunius-edsr-puta-HT25-Project/wiki/UX-%E2%80%90-Formative-Stage-%E2%80%90-Documentation)