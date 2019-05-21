Welcome to the Pineapple Chat Bot wiki!

## How to navigate wiki
You can see on this wiki's sidebar (to the right on your desktop) the table of contents essentially of all our pages. Simply read them in order to get a good understanding of how our project works and how to get started.

## General Overview
First, let's get started on how our project generally works so you have a more intuitive understanding.

The ChatBot takes input question about the university from the user, and returns an answer in the form of links or direct written response.

This is accomplished through the use of a database that holds crawled information from the university website using a Web Crawler. The database contains URLs as well as keywords. We use Amazon Lex to gather intent, then use the database to query for URLs. We then open the queried URLs using python and used spaCy to retrieve direct answers from the HTML.

TODO explanation goes here with possible inclusion of DFD lvl 0 and poster. We'll give a public link to the non-editable presentation here too.
Follow the steps on how to run the server, once the server is up and running, asking school related questions will yield answers depending on how well the bot understands the question. If able to gather the intent of the question, it will respond with a direct answer. If its unable to understand the intent, it will provide links that will closely relate to the question.
(Here is a link to our presentation)
[Our Final Presentation](https://docs.google.com/presentation/d/1LALFYkdv3AuGW4HP9_XYlj7tU0toPFzBi_ZuELjugGU/edit?usp=sharing)

## A Visual of How it Works
![demo screenshot](https://i.imgur.com/uQvX5rh.png)

These inputs and answers are not hard-coded. The intention (i.e. get email) and subject matter (i.e. the professor name) are intelligently grabbed by the Lex API. Variations on what words or grammar you use or even mispellings should for the most part still be understood by the bot. Lex API uses machine learning and language understanding to do this, all you have to do is train Lex with sample data.