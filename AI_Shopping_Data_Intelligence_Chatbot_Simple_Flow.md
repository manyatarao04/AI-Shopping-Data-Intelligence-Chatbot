# AI-Powered Shopping Data Intelligence Chatbot

## Project Gist

This project is an internal chatbot for company employees. Employees can ask questions in simple English about shopping and sales data instead of manually searching spreadsheets or preparing reports.

The chatbot can:
- Show past sales, revenue, profit and product performance.
- Predict future sales or product demand.
- Suggest possible business improvements.
- Simulate changes, such as increasing or reducing a product's price.

The main idea is: **Ask a business question → analyse the company data → get a clear answer with numbers, charts or tables.**

## How the Project Works

```text
Employee asks a question
          |
          v
   Streamlit Chat Interface
          |
          v
       LangGraph
   manages the workflow
          |
          v
  NVIDIA Nemotron understands
       the question
          |
          v
  Identify what the user needs
          |
     +----+----------+----------------+
     |               |                |
     v               v                v
Past data        Future sales     Recommendation /
analysis         prediction       What-if simulation
     |               |                |
     v               v                v
Python +         Forecasting      Python calculations
Pandas/SQL       model            and business rules
     |               |                |
     +---------------+----------------+
                     |
                     v
              Results are ready
                     |
                     v
       Nemotron explains the results
             in simple language
                     |
                     v
        Streamlit displays the answer
          with charts or tables
```

## Role of Each Main Technology

- **Python:** The main programming language. It performs the data analysis and calculations.
- **Pandas and SQL:** Read, organise, filter and analyse the company's sales data.
- **NVIDIA Nemotron:** Understands employees' questions and explains the results in natural language. It does not invent or calculate the actual business figures.
- **LangGraph:** Controls the flow of the chatbot. It decides which steps should run based on the user's question.
- **Machine Learning (for example, ARIMA):** Uses past sales data to estimate future sales or demand.
- **Streamlit:** Provides the chat screen where employees ask questions and view the answers.

## Main Types of Questions

1. **Past data:** “Which product had the highest sales last month?”
2. **Prediction:** “What could our sales be next month?”
3. **Recommendation:** “Which products should we consider promoting?”
4. **What-if analysis:** “What could happen to profit if we increase the price by 10%?”

The chatbot checks the available data, runs the relevant analysis and presents the result. Forecasts and what-if results are estimates, so the chatbot should explain the assumptions behind them.

## Important: Handling Unrelated Questions

The chatbot is designed for shopping and business data. If an employee asks something unrelated, it should politely explain its purpose and ask for a relevant question. If required data is missing, it should say so instead of making up an answer.

## Overall Development Flow

1. Collect and clean the shopping or sales dataset.
2. Use Python to calculate basic business values such as revenue and profit.
3. Build the LangGraph workflow to identify the question type and route it correctly.
4. Connect NVIDIA Nemotron to understand questions and explain results.
5. Add historical analysis, sales prediction, recommendations and what-if calculations.
6. Build the Streamlit chat interface.
7. Test the answers, calculations and complete workflow.

## One-Minute Project Explanation

“We are building an AI-powered chatbot for company employees to make shopping and sales data easier to understand. An employee can ask a question in normal English, such as which product made the highest profit or what sales might look like next month. Streamlit provides the chat interface, LangGraph manages the steps, and NVIDIA Nemotron understands the question and explains the answer. Python, Pandas and SQL handle the actual data analysis, while a machine-learning model is used for sales predictions. The chatbot can also provide business suggestions and run what-if simulations. If a question is unrelated to shopping or business data, it will politely guide the employee back to the supported topics.”

---
*This is a simplified project overview focused on the system flow and the purpose of its main components.*
