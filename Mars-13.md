Frontend Progress Report
Overview
This report outlines the progress made on the frontend and backend for the last couple of days.

Successes
Endpoint Integration:

Successfully integrated the new backend endpoints for starting game sessions, recording answers, and updating points.
Implemented session management so that a new game session is created on game start and points are updated after each answer.
Child Points Display:

Updated the game screens to display total points for each child per game type.
Integrated endpoints to fetch total points and individual game points, which now show correctly in the UI.
Media Playback:

Audio playback for questions works reliably across games, confirming that audio endpoints are functioning as expected.
Basic image loading in the Numbers game has been verified to work, and some images in the Letters and Locate games display correctly.
User Feedback:

Implemented UI animations and toasts to provide immediate feedback on correct and incorrect answers.
Session Updates:

When a user answers correctly or incorrectly, the session’s points (and thus the child’s overall progress) update in real time.
Difficulties and Challenges
Intermittent 502 Bad Gateway Errors:

We are experiencing occasional 502 errors from the Render server, leading to game disruptions. This affects gameplay intermittently, and the games may stop working for a few moments until the connection stabilizes.
Image Loading Issues:

In the Numbers game, only the first few images (e.g., for questions 1, 2, 3, and 4) are loading correctly.
In the Letters game, only the “E” image seems to display while other letter images fail to load.
In the Locate game, no images are loading for a specific child—even though the same images work fine for other children.
Database checks show that image records exist but many have an image size of 0 bytes, suggesting that images may not be loaded or stored correctly.
Data Inconsistencies:

We’ve encountered cases where new children have no session data, so the UI must fall back to displaying 0 points by default.
There is difficulty ensuring the correct pool of questions is selected based on the child's current points. In some cases, even when the child’s points increase, the questions available for selection seem to remain limited.
Deployment & Environment Concerns:

Some changes (like points updates on wrong answers) required waiting for a redeployment to take effect.
Questions remain about how production profiles and rebuilds impact the deployed application and database state. We need to ensure our CI/CD pipeline reliably builds and deploys the correct JAR to Render.
Next Steps
Investigate Render Service Stability:

Work with the backend team to monitor the Render server’s performance and stability, especially during high-volume requests.
Consider scaling the service or optimizing endpoint responses if high volume is a recurring issue.
Image Loading & Database Integrity:

Audit and re-import images to ensure they are correctly stored in the database.
Investigate why some images (particularly for the Locate and Letters games) have a size of 0 bytes, and resolve any resource loading issues in the backend.
Improve Question Selection Logic:

Revisit the filtering mechanism for selecting questions based on child points.
Evaluate if the threshold or range for acceptable question difficulties should be adjusted.
Enhanced Error Handling:

Implement robust error handling in the frontend to gracefully manage network errors or backend issues (such as 502 errors) to provide better user feedback.
UI/UX Refinements:

Expand the child details popup in the supervisor dashboard to include additional data like the number of questions answered and games played (pending backend support).
Provide clearer messaging when data isn’t available (e.g., showing “0 points” for new children).
Deployment Verification:

Confirm that production deployments correctly use the production profile (with the proper database) and that the new JAR is being deployed.
Ensure that environment variables are set correctly to avoid conflicts between local and production data.