```markdown
# X Post Generator using LangGraph

A Python-based generator for creating hilarious X (Twitter) posts, built using LangGraph and Gemini AI. This project demonstrates how to structure a tweet generation workflow as a stateful graph with iterative evaluation and optimization, ensuring the tweet meets criteria for humor, originality, and format.

## Project Overview

This project utilizes langgraph to create a directed graph that:

1. Initializes State: Accepts a topic, iteration count, and max iterations.

2. Generates Tweet: Creates an original, humorous tweet based on the topic.

3. Evaluates Tweet: Assesses the tweet for originality, humor, punchiness, virality, and format.

4. Conditional Branching: If approved, ends; if needs improvement, optimizes the tweet.

5. Optimizes Tweet: Refines the tweet based on feedback, then re-evaluates (up to max iterations).

## Features

* State Management: Uses TypedDict to maintain a consistent state across nodes, including tweet history.

* Modular Logic: Separate nodes for generation, evaluation, and optimization.

* Iterative Improvement: Loops through optimization and evaluation until approved or max iterations reached.

* AI Integration: Leverages Gemini AI models for generation, structured evaluation, and optimization.

* Graph Visualization: Includes code to render the graph structure using Mermaid.

## Technical Stack

* Language: Python

* Orchestration: LangGraph

* AI Model: LangChain Google GenAI (Gemini)

* Data Handling: typing.TypedDict, Pydantic

* Environment: python-dotenv

## Installation

1. Clone the repository:

   ```
   git clone https://github.com/your-username/x-post-langgraph.git
   cd x-post-langgraph
   ```

2. Install dependencies:

   ```
   pip install langgraph langchain-google-genai pydantic python-dotenv
   ```

3. Set up your Google API key in a `.env` file:

   ```
   GOOGLE_API_KEY=your_api_key_here
   ```

## How It Works

### The State

The TweetState keeps track of the topic, evaluation, tweet, feedback, iteration, and max_iteration:

```python
class TweetState(TypedDict):
    topic: str
    evaluation: Literal['approved', 'needs_improvement']
    tweet: str
    feedback: str
    iteration: int
    max_iteration: int
```

### The Graph Logic

The workflow follows a path with conditional looping:

* START → generate → evaluation → [conditional: END (approved) | optimize → evaluation (needs_improvement)]

## Usage

Run the script to see the output for a sample input:

```python
initial_state = {
    'topic': 'indian railways',
    'iteration': 1,
    'max_iteration': 5
}
final_state = workflow.invoke(initial_state)
print(final_state)
```

## Visualization

The project includes a utility to display the graph structure:

```python
from IPython.display import Image
Image(workflow.get_graph().draw_mermaid_png())
```
```
