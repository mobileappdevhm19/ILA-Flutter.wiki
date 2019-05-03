This describes the workflow how you will work with this GitHub Repository.

# Branches
- **master**: On the master branch is the latest version of the stable running app.
- **develop**: The develop branch is the latest changes
- **feature/***: All branches starting with "feature/" are for **feature issues** in development. After the "feature/" the next thing you write is the number of the issue, then a "-" and afterwards a very short description of the issue. For whitespaces use an underscore "_".
  - Example for [#3 Basic Login Screen](https://github.com/mobileappdevhm19/ILA-Flutter/issues/3): **feature/3-Login_Screen**
- **bug/***: Same convention like feature branches but for **bugs issues**.

# Issue/Bug Flow
1. Pick a feature/bug issue from the top of the ["ToDo" column](https://github.com/orgs/mobileappdevhm19/projects/1).  
1. Move(drag and drop) the issue to the "In progress" column. 
1. Open the issue and assign it yourself.
1. Create a new branch from the current develop branch and name it correctly(see Branches above)
1. Checkout the branch on your computer.
1. Implement until the DoD is fulfilled.
1. Commit and push your changes to your feature/bug branch.
1. Create a pull-request(PR) to the developer branch.
1. Move your issue to the "In review" column
1. Notify the others that there is an open PR ready for review.
1. If the reviewer approves the PR you can merge the PR otherwise fix the issues the reviewer mentioned.
1. Close the issue. The Issue will be moved automatically in the "Done" column.


# Definition of Done (DoD)
- There is an entry in the **CHANGELOG.md**.
- The issue is completely implemented like specified with tests.
- No test fails.
- Travis-CI is successful.