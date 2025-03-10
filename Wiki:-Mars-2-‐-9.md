This week, significant progress was made. Our focus was on integrating dynamic leveling functionality and updating the game selection interface to reflect real-time progress. The core improvements include:

A new leveling mechanism that increments the child’s level based on question performance. Enhanced question filtering based on the child’s current level. Updates to the GameSelection page to display each game’s current level and aggregate progress.

New Level Field for Questions: Each question now includes a level field (ranging from 0 to 100). This field determines the difficulty of the question.

Level Progression:

Correct Answer: Increases the child’s level by 4. Incorrect Answer: Decreases the level by 1 (with a minimum of 0). Question Selection Update: When fetching a question, the system now only retrieves questions where the question's level is less than or equal to the child’s current level. This ensures that as the child levels up, more challenging questions become available.

Session Lifecycle: A new session is started when a game is initiated. The session ends when the child quits the game or when the GameSelection page is exited to the teacher dashboard. Sessions now store the current level which is used to determine which questions are available. API Integration: The frontend communicates with the backend endpoints to start sessions, record answers, and fetch the latest session data. This ensures that UI elements, like the displayed level, are always in sync with the backend state.

Dynamic Game Buttons: Each game option (letters, numbers, locate) now displays: The game’s name. The child’s current level for that game (fetched from the latest session). Overall Progress Header: A header message at the top of the GameSelection page shows the child’s name and the sum of their levels across games, providing a quick overview of their progress.

Challenges and Solutions Dynamic Data Aggregation: Initially, the challenge was how to represent the child’s progress across multiple games. We decided to fetch the latest session data for each game type directly from the backend using a dedicated endpoint. This allowed us to accurately display the current level for each game on the GameSelection page.

Navigation and Data Passing: We encountered issues with passing the child’s name between fragments. The problem was resolved by ensuring that the childName was correctly retrieved and forwarded in the bundle from the Dashboard to GameSelection and then to GameFragment.

Level-Based Question Filtering: With the new approach, the question pool is dynamically filtered based on the child’s current level. Adjusting the query logic in the backend to accommodate this change was essential and has been successfully integrated into the frontend flow.