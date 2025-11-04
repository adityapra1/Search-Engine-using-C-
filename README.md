Code Explanation
Headers and Namespace:

<iostream> for input/output operations

<vector> for dynamic arrays (storing tokens and document IDs)

<map> for the inverted index data structure

<string> for string manipulation

<algorithm> for the transform function

Document Structure:
The Document struct contains an id (unique identifier) and content (the text of the document).

Tokenize Function:
Converts text into individual words (tokens) by:

Iterating through each character

Converting alphabetic characters to lowercase

Building tokens from consecutive alphanumeric characters

Storing complete tokens in a vector

buildInvertedIndex Function:
Creates an inverted index by:

Looping through all documents

Tokenizing each document's content

Mapping each unique token to a list of document IDs that contain it

Returns a map<string, vector<int>> where keys are tokens and values are document IDs

Search Function:
Retrieves documents matching a query by:

Converting the query to lowercase

Checking if the query token exists in the inverted index

Returning the vector of matching document IDs (or an empty vector if not found)

Main Function:

Creates 5 sample documents

Builds the inverted index from these documents

Prompts the user to enter a search query

Displays matching document IDs or a "no results" message

How to Use
Compile: ```bash
g++ -o search_engine searchengine.cpp

text

2. Run: ```bash
./search_engine
Enter a search term (e.g., "document", "first", "third") and the program will display all document IDs containing that term.

This implementation provides a foundational search engine that efficiently retrieves documents based on keyword searches using the inverted index data structure—a core concept in information retrieval systems.
