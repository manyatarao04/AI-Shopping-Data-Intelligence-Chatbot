# AI-Powered Shopping Data Intelligence Chatbot

## Project Plan --- Draft

**Project type:** Internal business-intelligence chatbot\
**Primary users:** Retail company employees and business teams\
**Status:** Initial draft\
**Proposed development duration:** 6 weeks

------------------------------------------------------------------------

## 1. Project Overview

The proposed project is an internal AI-powered chatbot that allows
company employees to ask questions about shopping and sales data using
natural language.

The chatbot will analyse company data and provide: - Historical sales,
revenue, profit and product-performance analysis. - Sales and demand
forecasts. - Data-driven business recommendations. - What-if scenario
simulations, such as changes in price, cost or demand. - Answers
supported by tables, charts and numerical results.

The solution will combine an NVIDIA Nemotron language model, LangGraph
workflow orchestration, Python-based data analysis and machine learning,
and a Streamlit user interface.

## 2. Project Objectives

1.  Make company sales data easier for employees to access and
    understand.
2.  Allow employees to ask business questions in simple natural
    language.
3.  Calculate important business measures accurately using Python and
    the available data.
4.  Forecast future sales or product demand where sufficient historical
    data is available.
5.  Identify products and business areas where improvements may increase
    profitability.
6.  Simulate possible business changes before decisions are made.
7.  Present results in a simple chat interface with relevant charts and
    tables.

## 3. Proposed Technology Stack

  -----------------------------------------------------------------------
  Component               Proposed technology     Purpose
  ----------------------- ----------------------- -----------------------
  Programming language    Python                  Main development
                                                  language

  Language model          NVIDIA Nemotron through Understand questions
                          NVIDIA NIM API          and generate
                                                  explanations

  Workflow orchestration  LangGraph               Manage the chatbot's
                                                  multi-step workflows

  Data processing         Pandas and NumPy        Clean, process and
                                                  analyse shopping data

  Machine learning        scikit-learn and        Build and evaluate
                          suitable forecasting    prediction models
                          libraries               

  Forecasting             ARIMA/SARIMA initially; Forecast sales or
                          alternatives if needed  demand over time

  Data storage            SQL database or CSV     Store and retrieve
                          files                   company data

  User interface          Streamlit               Provide the
                                                  employee-facing chatbot

  Model persistence       joblib or an equivalent Save and reload trained
                          supported method        models
  -----------------------------------------------------------------------

**Model selection note:** The source plan proposes starting with a
cost-efficient Nemotron model and considering a larger model if higher
reasoning quality is required. The exact model ID and API availability
should be checked in NVIDIA's current model catalogue before
implementation.

## 4. Proposed System Architecture

The system will contain the following main components:

1.  **Streamlit interface:** Accepts employee questions and displays
    answers, charts and tables.
2.  **LangGraph orchestrator:** Maintains workflow state and directs
    each question to the correct processing path.
3.  **NVIDIA Nemotron LLM:** Interprets natural-language questions and
    explains results returned by the analytical tools.
4.  **Data layer:** Provides access to sales transactions, product
    details and other available shopping data.
5.  **Analytics and machine-learning modules:** Calculate business
    metrics and generate predictions.
6.  **Business recommendation logic:** Uses analytical results and
    business rules to rank possible actions.
7.  **Storage and persistence:** Stores required conversation state,
    workflow checkpoints and trained models.

### High-level workflow

``` text
Employee enters a question
          |
          v
     Streamlit UI
          |
          v
   LangGraph workflow
          |
          v
   Identify user intent
          |
          +-------------------+--------------------+
          |                   |                    |
          v                   v                    v
  Historical analysis    Sales prediction    Recommendation /
                                              What-if analysis
          |                   |                    |
          v                   v                    v
     SQL / Pandas        Forecasting model     Python business logic
          |                   |                    |
          +-------------------+--------------------+
                              |
                              v
                   Results and calculations
                              |
                              v
                  NVIDIA Nemotron explains
                       the results
                              |
                              v
                  Streamlit displays answer,
                      chart or table
```

The LLM will not independently calculate or retrieve company figures.
Python, Pandas, SQL and machine-learning tools will perform the relevant
operations. The numerical results will then be passed to the LLM so it
can explain them in natural language.

## 5. Dataset Requirements and Preparation

The project will require shopping or retail data. The proposed data may
contain the following fields:

### 5.1 Sales transaction data

-   Date
-   Transaction ID, if available
-   Product ID
-   Quantity sold
-   Unit selling price
-   Discount or promotion details, if available

### 5.2 Product information

-   Product ID
-   Product name
-   Category or subcategory
-   Cost per unit
-   Supplier, if available
-   Inventory level, if available

### 5.3 Data preparation steps

1.  Load data from CSV files or a SQL database.
2.  Inspect the dataset and understand its columns.
3.  Identify missing values and decide whether to remove or fill them.
4.  Remove duplicate records where appropriate.
5.  Convert dates and numeric columns into suitable data types.
6.  Check unusual values and possible outliers.
7.  Create calculated columns required for analysis.
8.  Document missing fields and limitations.

### 5.4 Main business calculations

-   **Revenue** = Unit selling price × Quantity sold
-   **Cost** = Cost per unit × Quantity sold
-   **Profit** = Revenue − Cost
-   **Profit margin** = (Profit ÷ Revenue) × 100

Profit calculations require cost information. Time-series forecasting
requires a suitable date field and enough historical observations. If
required columns are missing, the chatbot must explain the limitation
rather than invent a result.

## 6. Chatbot Workflows

LangGraph will manage the chatbot through nodes and conditional edges.
Each node will perform a particular task, while the edges will determine
the next step.

### 6.1 Intent identification

The first stage identifies what the employee wants to do. Example intent
categories:

-   Historical data analysis
-   Sales or demand prediction
-   Business recommendation
-   What-if scenario analysis
-   Unsupported or unclear question

The identified intent determines which workflow should run.

### 6.2 Historical data analysis

This workflow will answer questions such as: - Which product generated
the highest revenue? - Which category has the highest profit? - What
were the monthly sales? - Which products have low profit margins?

Pandas or SQL will retrieve and calculate the required results.

### 6.3 Sales prediction

This workflow will use historical sales data to estimate future sales or
demand. It will: 1. Select the relevant historical data. 2. Prepare the
time series and required features. 3. Train or load a suitable
forecasting model. 4. Generate predictions for the requested period. 5.
Evaluate the model using suitable test data. 6. Return the forecast and
its evaluation information.

### 6.4 Recommendation workflow

This workflow will use actual business metrics, forecasts and defined
business rules to suggest possible actions, such as: - Promoting
high-margin products with moderate sales. - Reviewing low-margin or
slow-moving products. - Planning inventory based on predicted demand. -
Evaluating possible price changes. - Identifying products suitable for
promotions.

Recommendations should be ranked using estimated business impact where
the available data supports the calculation. The chatbot must
distinguish data-supported findings from assumptions or heuristic rules.

### 6.5 What-if scenario workflow

This workflow will simulate possible changes, for example: - What if the
selling price is reduced by 10%? - What if demand increases by 20%? -
What if product cost increases? - What if inventory is increased?

Python will calculate the estimated effect on revenue, cost, profit and
inventory. The chatbot will clearly label these results as simulations
based on the model and assumptions, not guaranteed outcomes.

### 6.6 Answer generation

The final workflow stage will provide the calculated results and the
original question to NVIDIA Nemotron. The model will produce a clear
explanation using the supplied results. Where relevant, the interface
will also display charts and tables.

## 7. Machine Learning and Predictive Analytics

The project may use the following models, depending on the dataset and
the complexity of the problem.

  -----------------------------------------------------------------------
  Model                   Proposed use            When it may be suitable
  ----------------------- ----------------------- -----------------------
  ARIMA/SARIMA            Sales or demand         Historical time-series
                          forecasting             data with useful
                                                  patterns

  Prophet                 Sales forecasting       Data with trends,
                                                  seasonality or holiday
                                                  effects

  Linear Regression       Baseline prediction     A simple, interpretable
                                                  starting model

  Random Forest           Product sales or profit Tabular data with
                          prediction              nonlinear relationships

  XGBoost/LightGBM        More advanced tabular   When feature
                          prediction              engineering and model
                                                  tuning are justified

  LSTM/RNN                Complex time-series     When sufficient data
                          patterns                and development
                                                  resources are available
  -----------------------------------------------------------------------

### Proposed model-development approach

1.  Begin with a simple baseline model.
2.  Prepare features and target values.
3.  For time-series forecasting, split the data chronologically. Train
    on earlier observations and test on later observations.
4.  Avoid random splitting for time-series forecasting because it can
    allow future information to leak into training.
5.  Compare model performance.
6.  Save the selected model and load it in the LangGraph prediction
    workflow.

### Evaluation metrics

-   **MAE (Mean Absolute Error):** Average absolute difference between
    actual and predicted values. Lower is better.
-   **RMSE (Root Mean Squared Error):** Gives greater weight to larger
    prediction errors. Lower is better.
-   **MAPE (Mean Absolute Percentage Error):** Expresses prediction
    error as a percentage. Use cautiously when actual values are zero or
    close to zero.

The final model should be selected based on its performance on held-out
data and its suitability for the available dataset.

## 8. NVIDIA Nemotron Integration

NVIDIA Nemotron will be used as the chatbot's language-understanding and
response-generation component.

Its responsibilities will include: - Interpreting employee questions. -
Helping identify the type of analysis requested. - Understanding the
numerical results returned by Python tools. - Explaining analytical
findings in simple language. - Formatting the final response.

The proposed integration is through NVIDIA's hosted NIM inference API
using an OpenAI-compatible client. The API key must be stored securely
in an environment variable or secrets manager and must not be hard-coded
into the source code.

**Important boundary:** Nemotron will not be treated as the source of
truth for sales figures. Actual data retrieval, calculations and model
predictions will be performed by the appropriate tools.

## 9. Handling Unrelated or Unsupported Questions

The chatbot is intended for shopping and business-data intelligence. It
should not attempt to answer unrelated questions as if they were part of
the project.

Proposed handling: 1. Identify whether the question relates to the
chatbot's supported business-data tasks. 2. If it is relevant, route it
to the appropriate workflow. 3. If it is unclear, ask the employee to
clarify. 4. If it is unrelated, politely explain the chatbot's scope and
suggest an example of a supported question. 5. If required data is
missing, explain what information is unavailable. 6. If a tool or model
fails, show a controlled error message instead of inventing an answer.

Example response for an unrelated question:

> I am designed to help with shopping and business data, including
> sales, profit, product performance and demand forecasts. Please ask a
> question related to these areas.

## 10. Streamlit User Interface

The Streamlit application will provide a simple chat-based interface for
employees.

Proposed interface features: - Chat input for employee questions. -
Conversation history. - Natural-language answers. - Tables showing
detailed numerical results. - Charts for product comparisons and sales
trends. - Error and warning messages for invalid questions or missing
data. - Clear labels for forecasts, assumptions and scenario
simulations.

The interface will call a backend function that runs the LangGraph
workflow and returns the answer together with any charts or tables.

## 11. Error Handling, Security and Data Controls

The project should include the following safeguards:

-   Validate user inputs, dates and scenario parameters.
-   Handle missing data and unavailable columns.
-   Catch errors from database access, API calls and model execution.
-   Provide clear messages when a workflow cannot complete.
-   Keep NVIDIA API keys outside the source code.
-   Use appropriate access controls for company data.
-   Prefer read-only access for analytical database queries.
-   Avoid presenting unsupported estimates as confirmed facts.
-   Log relevant errors and workflow outcomes without exposing
    confidential information.

## 12. Six-Week Development Roadmap

  -----------------------------------------------------------------------
  Week                    Main activities         Expected output
  ----------------------- ----------------------- -----------------------
  Week 1                  Set up Python and       Cleaned dataset,
                          libraries; obtain a     initial analysis and
                          sample dataset;         data requirements
                          inspect, clean and      
                          explore the data;       
                          calculate basic         
                          metrics.                

  Week 2                  Build a simple          Working basic
                          prototype that answers  data-query prototype
                          basic questions using   
                          Pandas, initially       
                          without an LLM or ML    
                          model.                  

  Week 3                  Learn and implement     LangGraph chatbot
                          LangGraph state, nodes  answering basic
                          and edges; connect the  analytical questions
                          LLM; build the          
                          historical-analysis     
                          workflow.               

  Week 4                  Build a baseline        Forecasting model and
                          forecasting model;      prediction workflow
                          evaluate it; save the   
                          model; integrate the    
                          prediction workflow.    

  Week 5                  Implement               Recommendation and
                          recommendation rules    scenario-analysis
                          and what-if             workflows
                          calculations; connect   
                          them to LangGraph.      

  Week 6                  Connect the backend to  Integrated demo-ready
                          Streamlit; test the     chatbot and test
                          complete application;   results
                          improve error handling  
                          and security; prepare   
                          documentation and demo. 
  -----------------------------------------------------------------------

The schedule is an initial estimate. It may be adjusted depending on
dataset availability and the time required to develop and evaluate the
forecasting model.

## 13. Testing and Evaluation Plan

The following areas will be tested:

1.  **Data accuracy:** Compare program calculations with manual
    calculations for revenue, cost, profit and margins.
2.  **Intent identification:** Check whether example questions are
    routed to the correct workflow.
3.  **LangGraph execution:** Test individual nodes and complete
    workflows.
4.  **LLM response quality:** Check whether answers accurately explain
    the supplied results without inventing figures.
5.  **Forecast accuracy:** Evaluate predictions using held-out data and
    report MAE/RMSE, with MAPE where appropriate.
6.  **Recommendation quality:** Check whether suggestions follow the
    defined business rules and do not contradict the data.
7.  **Scenario calculations:** Verify what-if results independently.
8.  **Reliability:** Test invalid questions, missing fields, API
    failures and interrupted workflows.
9.  **Security:** Check API-key handling and database permissions.
10. **User acceptance:** Demonstrate the chatbot to sample employees and
    collect feedback on usefulness and ease of use.

## 14. Expected Project Deliverables

At the end of development, the project is expected to include:

-   Cleaned and documented shopping dataset.
-   Data exploration and analysis notebook.
-   Python modules for data processing and business calculations.
-   LangGraph agent with intent identification and separate workflows.
-   NVIDIA Nemotron API integration.
-   Trained and evaluated forecasting model, if the data supports it.
-   Recommendation and what-if scenario modules.
-   Streamlit chatbot interface.
-   Test cases and evaluation results.
-   Project documentation and demonstration.

## 15. Initial Implementation Checklist

-   [ ] Confirm the dataset and available columns.
-   [ ] Set up the Python development environment.
-   [ ] Install and test the required libraries.
-   [ ] Obtain and securely configure the NVIDIA API key.
-   [ ] Explore and clean the shopping dataset.
-   [ ] Implement and validate revenue, cost, profit and margin
    calculations.
-   [ ] Build the first historical-analysis prototype.
-   [ ] Implement LangGraph state, nodes and conditional routing.
-   [ ] Connect NVIDIA Nemotron through the NIM API.
-   [ ] Develop and evaluate a baseline forecasting model.
-   [ ] Implement recommendation logic.
-   [ ] Implement what-if scenario calculations.
-   [ ] Build the Streamlit interface.
-   [ ] Test the individual modules and complete application.
-   [ ] Prepare documentation and a project demonstration.

------------------------------------------------------------------------

## 16. Assumptions and Open Decisions

The following points must be confirmed before or during implementation:

-   The final shopping dataset and its source.
-   Whether data will be accessed through CSV files, a SQL database or
    both.
-   Whether the dataset contains reliable cost, inventory, promotion and
    date fields.
-   The exact NVIDIA Nemotron model ID and API availability at
    implementation time.
-   The forecasting model that performs best on the actual dataset.
-   The business rules and constraints that should govern
    recommendations.
-   The deployment environment and employee access requirements.

**Scope note:** The project plan describes the proposed design. Features
such as profit analysis, demand forecasting, price elasticity and
inventory recommendations depend on the availability and quality of the
relevant data. The chatbot should state these limitations clearly.

------------------------------------------------------------------------

*Draft prepared from the uploaded project-plan document. Technical
choices and implementation details should be validated against the
actual dataset and the current versions of the selected services and
libraries.*
