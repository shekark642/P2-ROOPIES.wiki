Currently, we have only one main repository
- Our main goal is to make this forked repository and transition it into a new repository on a main branch
- We will have 3 different forks of the repository
- One fork is for front end, one fork is for back end, and one is for deployment
- these forks will be accessed by the entire group, but some team members will acces forks more often than other forks due to the responsibilities and tasks they are in charge of
- These forks will always be sent to the main branch only when they are working

Some key rules for branching
- never break the main code, and if a push does not work because of SQL, pom.xml, etc, we will revert changes to before the broken commit.
- we will also create branches for testing, and for pushes that may break the code
- test the code you are working on in these branches before you push the code to the main branch since we will know if the code works before it reaches the main code

