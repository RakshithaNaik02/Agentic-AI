# ShopWise AI -- Intelligent Shopping Assistant

## Overview

ShopWise AI is a conversational shopping assistant built as a Langflow
workflow. It is designed to help users find suitable products, compare
prices, understand customer reviews and make informed purchasing
decisions.

## Objectives

-   Understand users' budgets, preferences and requirements.
-   Search available product databases and connected shopping sources
    when available.
-   Compare prices, ratings, specifications and availability.
-   Summarize positive and negative customer reviews.
-   Recommend suitable alternatives and explain why they match user
    needs.
-   Analyze historical prices and sustainability information when
    supported by data.
-   Create personalized shopping lists.

## Workflow Architecture

``` text
Chat Input → Agent → Chat Output
```

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Chat Input                          Receives the user's shopping query.

  Agent                               Processes the query using its
                                      shopping instructions and
                                      configured language model.

  Chat Output                         Displays the generated response in
                                      the Playground.
  -----------------------------------------------------------------------

## Technology and Configuration

  Setting                 Value
  ----------------------- --------------------------------
  Platform                Langflow
  Export version          1.14.0
  Model provider          IBM WatsonX
  Language model          ibm/granite-4-h-small
  API endpoint            https://eu-de.ml.cloud.ibm.com
  Chat history messages   100
  Maximum iterations      15
  Calculator tool         Enabled
  Current date tool       Enabled
  API key in export       Blank

## Key Features

### Product recommendations

The agent aims to present three to five matching products when
appropriate, respecting the user's budget and preferences.

### Price intelligence

-   Compare prices across available sources.
-   Distinguish live prices from sample or outdated data.
-   Analyze historical price trends when available.
-   Label forecasts as estimates rather than guarantees.
-   Suggest waiting only when sufficient evidence supports it.

### Review intelligence

-   Highlight recurring positive feedback and common complaints.
-   Identify potentially suspicious review patterns cautiously.
-   Avoid unsupported accusations about fake reviews.

### Personalized shopping

-   Recommend alternatives.
-   Explain product advantages and disadvantages.
-   Create shopping lists based on user requirements.

## Expected Response Format

For product recommendations, the agent is instructed to provide:

1.  Product name.
2.  Current verified price.
3.  Important specifications.
4.  Rating and review summary, when available.
5.  Advantages and disadvantages.
6.  Why the product matches the user's requirements.
7.  Source and product link.

## Privacy and Trust

-   Ask permission before saving shopping preferences.
-   Ask permission before sending notifications.
-   Never request payment card details or passwords.
-   Avoid inventing product details, prices, ratings or discounts.
-   Clearly explain when information is unavailable.
-   Never pressure users to purchase products.

## How to Run

1.  Open Langflow.
2.  Import the supplied `shopwise.json` flow.
3.  Configure IBM WatsonX credentials and project settings as required
    by the provider.
4.  Open the Playground.
5.  Enter a shopping-related question.
6.  Review the agent's response.

### Example Queries

-   Suggest a laptop within my budget.
-   Compare two available products.
-   Summarize customer feedback for a product.
-   Help me prepare a shopping list.

## Limitations

The exported workflow contains three nodes and two connections. It does
not include connected product databases, shopping APIs, web-search
tools, review sources or historical price datasets. Therefore, live
prices, availability, verified reviews and historical trends cannot be
assumed to be available. Additional integrations and data sources are
needed to support those capabilities reliably.

The flow configuration was inspected to prepare this README; execution
and external integrations were not tested.
