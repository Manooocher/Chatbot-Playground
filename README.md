-----

**LangGraph + LangChain Chatbot Playground 🚀**

This repository contains a step-by-step development of a chatbot using **LangGraph**, **LangChain**, and **tool integration** (including memory, LangSmith tracing, and human-in-the-loop approval).

The repo is structured as a progressive journey — each script builds on the previous one.

## 📌 1. Basic Chatbot with StateGraph

We start with a minimal chatbot that maintains a state (messages) and responds to user inputs.

  * Defines `State` using `TypedDict`
  * Adds a `chatbot` node to the graph
  * Creates an interactive loop until user types `exit` or `quit`.

## 📌 2. Adding Stock Price Tool

Introduced a custom tool `get_stock_price` that returns fake stock prices.

  * Defined tool with `@tool` decorator

  * Bound tools to the model:

    ```python
    llm_with_tools = llm.bind_tools(tools)
    ```

  * The chatbot can now answer stock-related questions.

## 📌 3. Connecting Nodes and Tools

We build a graph:

`chatbot` node → tool invocation (`ToolNode`) → back to `chatbot`

  * `tools_condition` routes requests only when a tool is needed.
  * Graph visualization added with **Mermaid**.

## 📌 4. Interactive Chat Loop (Improved)

A refined version of the interactive chat loop:

  * Uses `HumanMessage` for messages
  * Handles first message separately when state is `None`.
  * Keeps conversation running smoothly.

## 📌 5. Adding Memory (Multi-threaded Conversations)

Introduced `MemorySaver` for persisting conversations across threads.

  * Each conversation is tracked by a `thread_id`.
  * **Example:**
      * Thread 1: Buy AMZN + MSFT stocks, continue adding
      * Thread 2: Query AAPL + MSFT separately
  * Memory ensures each thread has its own context.

## 📌 6. LangSmith Tracing

We add **LangSmith** integration for tracing.

  * `@traceable` decorator wraps the `call_graph` function.
  * Now every query + response cycle can be monitored and debugged in LangSmith.

## 📌 7. Human-in-the-Loop (HITL)

Finally, we integrate interrupts with human approval.

  * Added a second tool `buy_stocks` with confirmation:

    ```python
    decision = interrupt("Approve buying?")
    ```

  * If user approves → transaction succeeds

  * If declines → chatbot replies with rejection

  * Ensures human oversight in critical operations.

-----

### 🛠️ Tech Stack

  * LangChain
  * LangGraph
  * LangSmith
  * [Python 3.10+]

### 🚀 How to Run

1.  Clone the repo
2.  Install dependencies
    ```bash
    pip install -r requirements.txt
    ```
3.  Set your API key in `.env`
4.  Run notebooks step by step

-----
