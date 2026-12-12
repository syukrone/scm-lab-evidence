Q1: An Issue explains what needs to be changed or fixed, and a pull request shows the actual code changes made to solve it. Together, they keep a clear record of why a change was requested, how it was built, and who approved it before it goes into the project. This makes it easy for a team to track changes, run checks, and prevent accidental or unapproved edits.



Q2: The conflict happened because branch-a and branch-b both started from main and changed the exact same line in session2/conflict-demo.md to different things (staging vs. production), so Git couldn't tell which one to pick. Teams can reduce this by keeping branches short-lived, talking to teammates before editing the same files, and regularly pulling updates from main into their branch. Splitting work into smaller tasks and organizing files neatly also helps avoid overlapping edits. 



Q3: Merging straight into main skips the chance for teammates to review the code and catch bugs or mistakes before they break the main project. You also lose automated checks, helpful discussions about why something was written a certain way, and a clear approval trail. Because of that, main is much more likely to break and harder to fix later.

