# Closed-Book Student Handbook Assistant

## Project Overview

This project demonstrates how Prompt Engineering can reduce AI hallucinations by forcing the model to answer questions only from a provided document.

Instead of relying on its own knowledge, the AI acts as a "Closed-Book Assistant" and uses only the information available in the supplied Student Handbook.

If the required information is not present in the handbook, the AI must respond:

Information Not Found

## Objective

Build a prompt that:

- Uses only the provided document.
- Avoids hallucinations.
- Provides paragraph citations.
- Refuses to guess missing information.

## Prompt Engineering Techniques Used

- Context Injection
- Negative Constraints
- Citation Enforcement
- Closed-Book Question Answering
- Retrieval-Augmented Generation (RAG) Principles

## Recommended Model Settings

Temperature: 0

Reason:
A low temperature ensures more factual and consistent responses.

## Expected Outcome

The AI should answer only from the handbook and cite the paragraph where the answer was found.