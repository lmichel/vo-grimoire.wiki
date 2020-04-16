Thursday 15/04/2020

# Presentation of testPerceval.py

This little program allow you to search information in dm@iova.net mailbox archive

What can you do in the module : 
1. Display all the messages of the archive
2. Count the mails send by a person (you will specify her name)
3. Print the 5 first messages of the archive (so you can know the structure of a message)
4. Search a keyword (this will search a word/string in the content of all the messages)
5. Build a JSON with N first messages

# Inputs

Depends on what action you're gonna do, you will be asked to enter a name, keyword, number

# Output

All the results are printed in the console.
If you choose to build a JSON, it's save at sandbox/data/json

# How to use it

You will need to have Python 3.6 installed on your machine.
Also, i created a python virtual environment and i recommend you to do the same.

In this GitHub, you will find in sandbox/python/testPerceval two files : 
- testPerceval.py
- requirements.txt

You will need to pip install -r requirements.txt.

Then for launching the module : python testPerceval.py

Then you will be asked to type a number corresponding of the action you wanna do.
Depending to your choice, you will be asked to type another String or nothing.
