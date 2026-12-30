---
name: verify
description: Use the app like a real user in a real browser and collect proof. Use before saying that a change is done, and when reviewing a pull request.
---

# Verify a change

Tests passing is not enough. Use the product yourself and show what you saw.

1. Read the issue, its example cases and the change. Write down what a user should see.
2. Run the automatic checks and the browser tests.
3. Start the app with made-up test data. Never use the live system.
4. Go through each example case in a real browser. Click and type like a user, on the devices that the users have.
5. Try to break it. Choose what fits the change: double tap, reload, back button, lost connection, two users at the same moment, wrong input, and calling the server directly without permission.
6. Take screenshots. For a changed screen, take them before and after. Open the pictures and look at them.
7. Stop the app you started.
8. Report: what you did, what you saw for each case, the screenshots, and what you could not check. Never write that something works if you did not try it.
