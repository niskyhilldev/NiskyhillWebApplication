### BAM Nisky Hill Web Application (Web)

### Project Description
* This is the 'Web' branch of the frontend of the Nisky Hill Cemetery website project. The public-facing website was created using raw HTML, CSS, JS for the frontend. The administrative frontend is wrapped using the React framework, which provides a centralized interface for managing cemetery records, generating administrative forms, and assigning tasks. Wrapping the public website with React is encouraged as a future improvement.

### Project Specifications
* User Accounts & Roles: there are 2 different roles for this project: users and admins. Users can view the website frontend and search for residents on the 'search' and 'profile' pages, and admins have access to an admin dashboard (/admin). Controller or developer accounts can make changes or enter new data into the database; generate internment records, internment cards, and cerificates of ownership; and assign tasks to the superintendent, which sends automated email reminders. Superintendent accounts simply display residents and lots with their associated information. Currently, the database only has our capstone team and the Bethlehem Area Moravians team as authorized users, so you'll need to have your emails added at the beginning of the semester in order to mess around with the admin interface. There are also dummy superintendent and controller accounts that can log in and interact (superintendent@moravianvillage.com, controller@moravianvillage.com)

* The Home, History, Notable Residents, and FAQs pages are all static pages. 
* The Contact page, while mostly static, uses a service called FormSubmit to send messages directly to the sponsor's email account. This service is super convenient since it hides the sponsor's email from being on the frontend.
* The Find a Grave and Profile pages directly touch the database and allow users to search the database for buried residents. Users can filter by burial year and section. The Profile page also contains an interactive map, where each resident is connected to a set of coordinates.
* The Administrative page displays a banner with options for lot functionality, resident functionality, and the to-do list. On the lots and residents pages, all admin users can filter and search to display with correct parameters. Accounts with the correct privileges (developers and controllers) can add new lots and generate the forms which will be saved in the database. The to-do list page allows developers and controllers to add tasks that will send automated email reminders for tasks to the superintendent. These can be open, completed, or removed.

* Database: included below are our database ERD and schema:
![Database ERD](https://github.com/tjs226/BAM_Niskey_Hill/blob/Web/img/Nisky_ERD.png)
![Database schema](https://github.com/tjs226/BAM_Niskey_Hill/blob/Web/img/Nisky_Schema.png)

* Internal REST API:
  * GET - `/residents/search?name` : Given a name, search for residents in the database with a matching first, middle, or last name
  * GET - `/sections/all` : Get all sections
  * GET - `/lots/residents/search` : Given a section or lot, perform a lot search matching those parameters
  * GET - `/lots/residents/search?section` : Given a section, perform a resident search matching those parameters
  * PUT - `/residents/update` : Update a resident's information
  * PUT - `/lots/update` : Update a lot's information
  * DELETE - `/residents/delete` : Delete a resident
  * DELETE - `/lots/delete` : Delete a lot
  * GET - `/auth/user` : Handle user auth for admin dashboard
  * GET - `/auth/user/status` : Get remaining token time and sets a timeout to redirect
  * POST - `/forms/generate` : Generate administrative PDF forms using submitted form data and AcroForm field mappings.

### Running the Project
If you are testing purely frontend changes (as in, no need to connect with the database), using Node.js and running `npx http-server` is the best method (that, or using LiveServer). 

The React admin frontend requires Node.js and npm: 
* NOTE: cookie settings need to be updated for local testing so that localhost port can be used (change domain and setSecure to false --> navigate to Server.java in the Backend --> edits that are needed are commented) *

* navigate to the admin directory
* install dependiencies using `npm install`
* run `npm run dev` to launch the development server

General tip when making changes to the frontend is to test how the changes look on different browsers. There were many times during development where a change would look good on Safari, but would not be functional on Chrome - so make sure to test this out before deploying.
