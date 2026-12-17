# AI-Powered Business Intelligence Chatbot

An intelligent conversational interface for business data querying,
analysis, recommendations, and statistical forecasting.

------------------------------------------------------------------------

## Overview

The **AI-Powered Business Intelligence Chatbot** enables users to
interact with business data using natural-language questions instead of
manually writing SQL queries or navigating multiple reports.

The application connects an existing AI model to a MySQL database
through the **Model Context Protocol (MCP)**. **LangGraph** orchestrates
the workflow, while Python handles database operations, business
calculations, recommendations, and statistical estimates.

## Core Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  Natural-language querying           Ask questions about business data
                                      without manually writing SQL.

  Business analytics                  Analyse sales, revenue, growth,
                                      averages, and product performance.

  Business recommendations            Identify potential issues and
                                      opportunities using predefined
                                      business rules.

  Statistical forecasting             Estimate future sales, revenue, and
                                      demand using historical data.

  Data visualisation                  Present results through tables,
                                      charts, and summaries.

  Conversational interaction          Support follow-up questions and
                                      contextual queries.
  -----------------------------------------------------------------------

## Technology Stack

  -----------------------------------------------------------------------
  Component               Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                Streamlit               Chat interface and
                                                  visualisations

  AI model                Existing LLM (to be     Understand questions
                          selected)               and generate structured
                                                  requests

  Orchestration           LangGraph               Manage and coordinate
                                                  workflow steps

  Backend                 Python                  Business logic and
                                                  calculations

  Database communication  MCP                     Expose and call
                                                  database tools

  Database                MySQL                   Store structured
                                                  business data

  Data processing         Pandas                  Process and analyse
                                                  retrieved data

  SQL validation          SQLGlot                 Parse and validate SQL
                                                  queries
  -----------------------------------------------------------------------

## System Architecture

``` text
                  USER
                    |
                    v
           STREAMLIT INTERFACE
                    |
                    v
           LANGGRAPH ORCHESTRATOR
                    |
                    v
             EXISTING AI MODEL
          (Question Understanding)
                    |
                    v
           PYTHON BUSINESS LOGIC
             /       |       \
            /        |        \
       SQL Query  Analysis  Forecasting
            \        |        /
             \       |       /
                    |
                    v
                MCP CLIENT
                    |
                    v
                MCP SERVER
              (Database Tools)
                    |
                    v
              MYSQL DATABASE
                    |
                    v
             PROCESSED RESULTS
                    |
                    v
          AI RESPONSE GENERATION
                    |
                    v
             STREAMLIT OUTPUT
```

## Workflow

1.  **User input:** The user submits a business-related question through
    Streamlit.
2.  **Question understanding:** The AI model interprets the question and
    identifies the required operation.
3.  **Workflow orchestration:** LangGraph manages the execution process
    and routes the request.
4.  **Business logic:** Python prepares and validates SQL requests or
    performs the required calculations.
5.  **Database access:** The MCP Client calls the appropriate tools
    exposed by the MCP Server.
6.  **Data retrieval:** The MCP Server accesses the MySQL database and
    returns the requested data.
7.  **Result processing:** Python analyses the retrieved data and
    applies relevant business rules or statistical methods.
8.  **Response generation:** The AI model turns the results into a
    clear, understandable explanation.
9.  **Output:** Streamlit displays the response with relevant tables,
    charts, or summaries.

## Example Use Cases

### Database Querying

-   What were the total sales last month?
-   Which products generated the highest revenue?

### Business Analysis

-   Compare this month's sales with the previous month.
-   Which product categories are underperforming?

### Business Recommendations

-   Which products should be restocked?
-   Which products have high inventory but low sales?

### Future Estimates

-   Estimate next month's sales.
-   What is the expected demand for a particular product?

*Recommendations will use predefined business rules and database
results. Future estimates will use statistical forecasting methods based
on historical data.*

## Development Roadmap

-   [ ] Prepare and clean the CSV/Excel dataset.
-   [ ] Design the MySQL database schema and import the data.
-   [ ] Develop the MCP Server and database tools.
-   [ ] Develop and test the MCP Client.
-   [ ] Select and integrate an existing AI model.
-   [ ] Connect the AI model, LangGraph, and MCP.
-   [ ] Implement SQL generation and validation.
-   [ ] Implement business analytics.
-   [ ] Implement rule-based recommendations.
-   [ ] Add statistical forecasting.
-   [ ] Develop the Streamlit interface.
-   [ ] Integrate and test the complete application.

## Project Scope

The project will use an existing AI model rather than train a custom
model. The AI model will interpret user questions and assist with
generating structured database requests. Python will handle controlled
database operations, business calculations, rule-based recommendations,
and statistical forecasting.

The initial version will focus on structured business data stored in
MySQL, with MCP providing controlled access to database operations.

## Future Enhancements

-   Interactive business intelligence dashboards
-   Additional forecasting methods
-   Support for multiple databases
-   Expanded business analytics
-   Improved conversational context and follow-up queries

------------------------------------------------------------------------

**Project Status:** Architecture design and initial development
planning\
**AI Model:** To be finalised\
**Database:** MySQL
