# Technology Stack
As this project involves several layers of applications, it is essential for our team to be clear of which technology/tools we use.
This document serves as a summary of the different technology/tools that we use for our project.

## Scraper
We have two different sources to read our data from, each of which requires a scraper.

### Student Portal Scraper
For the student portal scraper, we are using [https://github.com/revalo/rfp-bot]() as a starter code to create a scraper for a page that requires authentication.

### Facebook Scraper
For the facebook scraper, we need to build a scraper that interacts with the facebook graph API. We are looking at [https://lorenstewart.me/2017/03/12/using-node-js-to-interact-with-facebooks-graph-api/]() for now, to get started.

## Database
For our database, we plan to use the SQLite. SQLite is lightweight compared to other options (such as MySQL, PostgreSQL, etc), and does not require installation. The downside of SQLite is that the database is limited to a relatively small size (approximately 2 GB), which we believe should not be a bottleneck for our specific project.

## Backend
Flasks has simplicity, flexibility and fine-grained control. As not all of the members of the group are familiar with backend, we chose to use flask, which is relatively easier to use, for this project to be a learning opportunity of the backend side of all members

## Frontend
For our frontend, we will create a chatbot available in Facebook Messenger. We will use Dialogflow, a free chatbot platform owned by Google, to process speech patterns and filter out useful data to deploy information with the purpose of enhancing user experience. Here is a comparative table of several chatbot plaforms we looked at [https://chatbotsjournal.com/25-chatbot-platforms-a-comparative-table-aeefc932eaff](). 