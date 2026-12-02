# BAM Niskey Hill Web Application (main)
Codebase for the Lehigh 2025 Capstone team for Bethlehem Area Moravians - Nisky Hill Cemetery Project.     

## Remarks
This README is a Summary of the Notes/Errata Sheet which can be requested from the sponsor (Erik Sink) which is most likely how you got the link to this repository !!!. That document contains the username and password for the team GitHub account, you will need to sign in and add yourself (Personal GitHub Accounts) as collaborators. 

This repository is public and can be viewed and cloned by anyone. Direct contributions require appropriate GitHub permissions. Current repository ownership and administrative access have not been verified.

## About this Repository 
Each Brach (and somtimes folders within) contains a readme document pertiaining to all the information needed for development. Below is a guide to the branch strucutre in this repository: 

1. Main 
    * Unused 
    * Only contains this readme file
2. Backend-2026
    * Currently used Server implementation worked on by Capstone 2026 team.
        * Updates were made to allow for document generation and use with React front-end.
    * Holds the Server files (Server Folder)
        * Has a bash script to pull Web files and put them in the correct spot for testing
    * Holds the SQL scripts and Java files (Database folder) used to:
        * Build the database (relational model)
        * Enter Sample Data
        * enter the Real data from the CSV files
        * Enter map coordinates for the map 
        * Also has the Database Schema and ERD
2. Server
    * Original Server utilized by Capstone 2025 team, originally kept for legacy during development in 2026 in case of rollback.
    * Now defunct, all changes should be made to Backend-2026 to maintain compatibility with current front-end
3. Map 
    * Where the interactive map was developed 
    * No Longer in use as this branch was merged to the Web branch 
4. Scripts 
    * Scripts used to clean data for entry into database
5. Web 
    * The entire front end is on this branch in a very specific file structure
6. Heroku-Deployment
    * Branch used for deployments 
    * All of the deployment history lives here 
    * Bash Scripts pull work from other branches (make sure you git pull )
    * Linked to Heroku 

