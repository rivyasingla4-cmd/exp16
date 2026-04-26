Experiment 16

NLP Techniques on Text Data in Python

Name: Rivya Singla
PRN: 25070123091
Batch: ENTC B2

⸻

Aim

The aim of this experiment is to understand and implement basic Natural Language Processing techniques using Python. These techniques include tokenization, stop word removal, stemming, lemmatization, part of speech tagging, and word frequency analysis.

⸻

Theory

Natural Language Processing is a field of computer science and artificial intelligence that focuses on the interaction between computers and human language. It helps machines understand, interpret, and process text data.

NLTK is a popular Python library used for NLP tasks. It provides tools for text processing such as tokenization, classification, stemming, tagging, and parsing.

Important concepts used in this experiment

Tokenization
It is the process of breaking text into smaller parts such as words or sentences

Stop Word Removal
Common words like is, the, and in are removed because they do not add much meaning

Stemming
It reduces words to their base or root form, often by removing suffixes

Lemmatization
It converts words to their meaningful dictionary form

Part of Speech Tagging
It identifies the grammatical role of each word in a sentence

Word Frequency
It counts how often each word appears in a text

⸻

Code and Explanation

1. Download Required NLTK Data

NLTK datasets are downloaded for performing various NLP tasks.

Explanation
punkt is used for tokenization
stopwords is used to remove common words
wordnet is used for lemmatization
tagger is used for part of speech tagging

⸻

2. Word Tokenization

Text is broken into individual words.

Explanation
word_tokenize function splits a sentence into words
Each word becomes an element in a list

Example output shows each word separated

⸻

3. Sentence Tokenization

Paragraph is split into sentences.

Explanation
sent_tokenize function divides text into sentences
Useful for analyzing large text data

⸻

4. Stop Word Removal

Common words are removed from text.

Explanation
Stop words are stored in a set
Words are filtered using a condition
Only meaningful words are kept

⸻

5. Stemming

Words are reduced to their root form.

Explanation
PorterStemmer removes suffixes from words
Output may not always be a proper word
Example playing becomes play

⸻

6. Lemmatization

Words are converted into meaningful base form.

Explanation
WordNetLemmatizer uses vocabulary and grammar
Produces correct dictionary words
Example studies becomes study

⸻

7. Part of Speech Tagging

Words are assigned grammatical roles.

Explanation
Each word is labeled as noun, verb, adjective, etc
Helps in understanding sentence structure

Common tags
NNP Proper noun
VBZ Verb
DT Determiner
JJ Adjective
NN Noun

⸻

8. POS Tagging Implementation

Sentence is tokenized and tagged.

Explanation
pos_tag function assigns tags to each word
Output shows word and its role

⸻

9. Word Frequency Count

Counts occurrence of each word.

Explanation
FreqDist function is used
It calculates how often each word appears
Useful for text analysis and keyword extraction

⸻

Conclusion

In this experiment, basic Natural Language Processing techniques were implemented successfully using NLTK. Different operations such as tokenization, stop word removal, stemming, lemmatization, part of speech tagging, and word frequency analysis were performed on text data.

These techniques help in preprocessing and understanding textual information, which is essential for applications like chatbots, sentiment analysis, and search engines. The experiment provided a strong foundation in handling and analyzing text data using Python.
