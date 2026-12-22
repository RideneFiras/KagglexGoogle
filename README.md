# Airline Assistant

A chat assistant for airline customers. It answers common travel questions and collects the details needed to open a request: name, flight number, problem and email. Built as the capstone for the Google x Kaggle 5-day Generative AI course.

![The assistant asking for a name and a flight number](assets/demo.png)

## What makes it a bit tricky

Customers don't answer in order. Halfway through giving their details, someone will ask if they can bring their cat. The assistant has to answer that, then carry on where it stopped.

For each message, Gemini first decides whether it is a question or a personal detail:

- **A question** is compared with the FAQ using embeddings. If nothing is close enough, the assistant doesn't use a match.
- **A detail** goes through a second call that pulls out only the useful part, so "my name is Firas" is saved as "Firas". If it can't find one, it asks again.

![The assistant answering a question about bringing a cat, then showing the details collected so far](assets/demo2.png)

## Built with

Gemini 2.0 Flash, `text-embedding-004`, NumPy for the similarity search, and Gradio for the chat window.

## Run it

Open `5day.ipynb` in Kaggle, add your Gemini key under **Add-ons > Secrets** with the name `GOOGLE_API_KEY`, and run all the cells. The chat opens at the end.

## Limits

The FAQ is a short list written for the demo, and nothing is connected to a real airline system.
