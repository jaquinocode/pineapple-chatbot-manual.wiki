Boto3 is the name of the python library used that allows you to access AWS services. Since Lex is an AWS service we need boto3 to access AWS and therefore access Lex.

Read the Quick Start guide here on how to set it up and getting the credentials verified.
https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

If the above link becomes outdated, you can always try a web search on how to connect to AWS using python.

Once you have this working, you should now be able to run the python server file we have called `app.py` in the CustomBot folder.

You can now use the boto3 library which lets you use python to play with the Lex API. We use the LexModelBuildingService class linked [here](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lex-models.html) to actually make our bot which you can see examples of its use looking at the code in our `app.py` file. We use the LexRuntimeService class linked [here](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lex-runtime.html) to actually take in input and give an answer which you can see in `app.py` as well.

In order to use `app.py` for yourself properly, you need to change the code a little to specify the name of the bot you just made on the website GUI for Lex and any other personalized info. To learn more about this, read the links given above about the LexModel and LexRuntime classes.