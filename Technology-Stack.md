# Technology Stack
As this project involves several layers of applications, it is essential for our team to be clear of which technology/tools we use.
This document serves as a summary of the different technology/tools that we use for our project.
Below is a diagram of our application.

![](https://www.lucidchart.com/documents/view/06bb7f97-8b1c-4a4b-92c7-88db37b612ab)
![](https://www.lucidchart.com/documents/view/06bb7f97-8b1c-4a4b-92c7-88db37b612ab)


## Student Portal Scraper
For the student portal scraper, we are using [https://github.com/revalo/rfp-bot]() as a starter code to create a scraper for a page that requires authentication.

## Database
For our database, we plan to use the SQLite. SQLite is lightweight compared to other options (such as MySQL, PostgreSQL, etc), and does not require installation, which means easier setup. The downside of SQLite is that the database is limited to a relatively small size (approximately 2 GB), which we believe should not be a bottleneck for our specific project.

## Backend
Flasks has simplicity, flexibility and fine-grained control, which makes it easy to use. As not all of the members of the group are familiar with backend, we chose to use flask, so that this project to be a learning opportunity of the backend side of all members

## Frontend
For our frontend, we will create a Facebook Messenger Chatbot. We will use Dialogflow, a free Google platform, that will allow us to process speech patterns and filter out useful data. We believe this will help us enhance user experience. Here is a comparative table of several chatbot options we looked at [https://chatbotsjournal.com/25-chatbot-platforms-a-comparative-table-aeefc932eaff](). 