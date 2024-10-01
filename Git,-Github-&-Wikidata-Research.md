# Git, Github & Wikidata Research

This page outlines my research and learnings about Git, GitHub as a version control platform, and working with the Wikidata API.

## 1. Git as a Version Control System
Git is a distributed version control system that helps developers track and manage changes in their projects. Below are some important features and concepts I explored:

### Key Concepts:
Distributed Version Control: Every user has a complete copy of the project history, making it easy to collaborate without a central server.  
Branching and Merging: Git supports lightweight branching, making it easy to test new features without affecting the main code.  
Snapshots (Commits): Every change is stored as a snapshot of the project, which allows developers to revert to previous versions if needed.  

### Commands I Practiced:

**git init:** Initializes a new Git repository.    
**git add <file>:** Stages changes for the next commit.   
**git commit -m "message":** Commits changes to the local repository with a message.  
**git branch <branch_name>:** Creates a new branch.  
**git remote add origin <repository-url>:** This command establishes a link between your local Git repository and a remote repository.  
**git push -u origin main:** This command uploads your local changes from the main branch to the origin remote repository and sets up a tracking relationship so future pushes and pulls can be done with simpler commands.  
**git pull origin main:** This command retrieves the latest changes from the main branch of the origin remote repository and merges them into your current branch, ensuring your local repository is up to date with the remote.  
**git log:** This command provides a detailed history of commits in your current branch, helping you track changes and understand the project's development over time.  

### Used Resources:
[Git For Ages 4 And Up](https://youtu.be/1ffBJ4sVUb4)  
[Git Tutorial For Dummies](https://youtu.be/mJ-qvsxPHpY?si=lOxJUiW-572vItil)  
[Git and GitHub Tutorials #5 - Understanding GitHub Issues](https://youtu.be/TKJ4RdhyB5Y?si=OOtfnlA0uutu9rAj)  
[Official Git Documentation](https://git-scm.com/doc)  


# 2. GitHub: A Platform for Collaboration
GitHub provides a platform for hosting Git repositories and collaborating with others. It adds additional functionality, including issue tracking, pull requests, and CI/CD workflows.

## Key Features of GitHub:
Pull Requests: A way to propose changes to a project and discuss them before merging.  
Issues: A built-in tool for tracking bugs, tasks, and feature requests.  
Actions: Automate tasks like testing code and deploying applications.  

## Practical Applications:
Created and managed both public and private repository.  
Used pull requests to review and merge changes into the locale repository.  
Customized issues and labels to organize tasks.  


# 3. Exploring the Wikidata API
Wikidata is a free, open database that stores structured data. It can be queried through an API to retrieve data about entities such as people, places, and concepts.  

## API Tests:
Search for an Entity:  
https://www.wikidata.org/w/api.php?action=wbsearchentities&search=vancouver&language=en&format=json  
This query searches for "Vancouver" and returns its Wikidata entity ID (Q24639).  

## Retrieve Entity Details:
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q24639&format=json  
This retrieves detailed data for Vancouver, including many aspects.  
