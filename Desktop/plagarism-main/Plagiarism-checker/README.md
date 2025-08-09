# Plagiarism-checker-Python

This repo consists of a source code of a Python script which detects plagiarism in a textual document using **cosine similarity**.



## How is it Done?

We all know that computers are good with numbers; so in order to compute the similarity between two text documents, the textual raw data is transformed into vectors => arrays of numbers and from that, we make use of basic knowledge of vectors to compute the similarity between them.

This repo contains a basic example on how to do that.


## Getting Started

```bash
git clone https://github.com/Joylyn-M-L/plagarism_checker.git
```

## Dependencies

Before you begin playing with the source code, you might need to install dependencies just as shown below;

```bash
pip3 install -r requirements.txt
```

## Running the App

To run this code you need to have your textual documents in your project directory with the **.txt** extension. When you run the script, it will automatically load all the documents with that extension and then compute the similarities between them as shown below;

```bash
$-> cd Plagiarism-checker-Python
$ Plagiarism-checker-Python-> python3 app.py
('mary.txt', 'masha.txt', 0.12768191616857427)
('joylyn.txt', 'masha.txt', 0.1677029613628096)
('joylyn.txt', 'mary.txt', 0.3482796449143081)
```

## A Python Library?

Would you like to use a Python library instead to help you compare strings and documents without spending time writing the vectorizers by yourself, then take a look at [Pysimilar](https://github.com/Joylyn-M-L/plagarism_checker.git)

## Explore it 

Explore it and twist it to your own use case. In case of any questions feel free to reach me directly at *joylynlasrado@gmail.com*.

## Issues

In case you have any difficulties or issues while trying to run the script
you can raise an issue. 

## Pull Requests

If you have something to add, I welcome pull requests on improvement; your helpful contribution will be merged as soon as possible.

