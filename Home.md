Welcome to the Pineapple Chat Bot wiki!

## How to navigate wiki
You can see on this wiki's sidebar (to the right on your desktop) the table of contents essentially of all our pages. Simply read them in order to get a good understanding of how our project works and how to get started.

## General Overview
First, let's get started on how our project generally works so you have a more intuitive understanding.

The ChatBot takes input question about the university from the user, and returns an answer in the form of links or direct written response.

This is accomplished through the use of a database that holds crawled information from the university website using a Web Crawler. The database contains URLs as well as keywords. We use Amazon Lex to gather intent, then use the database to query for URLs. We then open the queried URLs using python and used spaCy to retrieve direct answers from the HTML.

<img src="https://i.imgur.com/mvZrvIN.png" alt="drawing" width="400"/>

_This flow diagram is a general overview of the entire project. It was taken from our presentation/poster. Please see our presentation and poster links on the sidebar for more helpful visuals/text._

To explain the diagram simply, a user first enters a question into the website. Then this input gets fed to Amazon Lex which puts this input into an intention category like the GetEmail intention category or GetPhoneNumber depending on the words they used to ask the question. Lex also extracts the relevant subject words (i.e. professor name), note that we chose to call this an entity so for instance Dr. Kang would be an entity and wanting to get her email is the intention. This is what the 'interpretations' part of the diagram is showing, it's the entity and intention extracted from Lex. sPacy will then get this info and use it to find the email/number or whatever data from the entity by searching the website.

Then we extract the most relevant links that we can find based off these input words (keywords) in our database. Our MySQL Database holds the most relevant links for certain keywords, sort of like what a search engine would do. Once we get the most relevant URL that holds these entities' info then we send sPacy to get the appropriate data needed which of course requires good data labeling from sPacy and then we give the found info back to the user.

In the case that we can't find any data on this entity or we can't understand the user's intention/entity we just give the user the most relevant link we could find based off their input words (keywords) and hope that any info they want will be there.

In summary, once you get the server and website set up and running (which we've outlined in the guide on the sidebar), asking school related questions will yield answers depending on how well the bot understands the question. If able to gather the intent of the question, it will respond with a direct answer. If its unable to understand the intent, it will provide links that will closely relate to the question.

## A Short Visual
![demo screenshot](https://i.imgur.com/uQvX5rh.png)

These inputs and answers are not hard-coded. The intention (i.e. get email) and subject matter (i.e. the professor name) are intelligently grabbed by the Lex API. Variations on what words or grammar you use or even mispellings should for the most part still be understood by the bot. Lex API uses machine learning and language understanding to do this, all you have to do is train Lex with sample data.

## Contact
You can email us if you have questions. Be aware that we're busy like everyone else so if what you need can instead be solved by reading the API docs more extensively or searching for how to do something on the web than you should do that instead.
* Neil Manimtim nm31997@gmail.com
* Juan Aquino juanaquinomail@gmail.com
* Calvin Han calvinhan13@gmail.com
* Jesus Gonzales jgonz244@hotmail.com
* Erick Cilia ericknoe691@yahoo.com