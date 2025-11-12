# Customer Support Prompt Chain System

An intelligent customer support system for banking that uses a 5-stage prompt chain to process customer queries and generate personalized responses.

## 📋 Overview

This project implements a sequential prompt chain that:
1. **Interprets** customer intent from free-text queries
2. **Maps** queries to possible support categories
3. **Selects** the most appropriate category
4. **Extracts** relevant details from the query
5. **Generates** personalized customer responses

## 🎯 Problem Statement

Banking customers often express their concerns in varied, unstructured ways. This system processes natural language queries and routes them to the appropriate support category while extracting key information and generating helpful responses.

## 🏗️ Architecture

### Sequential Prompt Chain

```
Customer Query → Stage 1: Intent → Stage 2: Categories → Stage 3: Selection → Stage 4: Details → Stage 5: Response
```

Each stage builds upon the previous one's output, creating a logical reasoning chain from understanding to action.

## 📦 Categories

The system classifies queries into 8 distinct categories:

| Category | Description |
|----------|-------------|
| **Account Opening** | New account inquiries |
| **Billing Issue** | Charges, fees, disputes |
| **Account Access** | Login, password problems |
| **Transaction Inquiry** | Specific transaction questions |
| **Card Services** | Card-related requests |
| **Account Statement** | Statement access/download |
| **Loan Inquiry** | Loan products and applications |
| **General Information** | General banking questions |

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- No external dependencies required (uses only standard library)

### Installation

```bash
# Clone the repository
git clone https://github.com/LucylleMakachia/Prompt-Chaining.git

# Navigate to the project directory
cd Stage_1_Prompt_Chaining_to_Break_Down_A_Complex_Task.ipynb

# Run the script
python Stage_1_Prompt_Chaining_to_Break_Down_A_Complex_Task.ipynb
```

### Alternative: Google Colab

Open the notebook directly in Google Colab:
[![Open In Colab](https://colab.research.google.com/drive/1haV-VR48FIRMjUOvM75ftphrVPziwr96?usp=sharing)]
https://colab.research.google.com/drive/1haV-VR48FIRMjUOvM75ftphrVPziwr96?usp=sharing 

## 💻 Usage

### Basic Usage

```python
from prompt_chain import run_prompt_chain

# Process a customer query
query = "I was charged a Ksh. 3500 fee yesterday that I don't recognize"
results = run_prompt_chain(query)

# Access intermediate outputs
intent = results[0]              # Stage 1: Intent interpretation
categories = results[1]          # Stage 2: Possible categories
selected_category = results[2]   # Stage 3: Selected category
details = results[3]             # Stage 4: Extracted details
response = results[4]            # Stage 5: Generated response

print(f"Response: {response}")
```

### Function Signature

```python
def run_prompt_chain(customer_query: str) -> list:
    """
    Execute the 5-stage prompt chain.
    
    Args:
        customer_query (str): The customer's free-text query
        
    Returns:
        list: [intent, categories, selected_category, details, response]
    """
```

## 📊 Example Output

**Input Query:**
```
"My credit card was stolen, ending in 4532"
```

**Output:**
```
Stage 1 - Intent: 
  Customer needs assistance with their banking card.

Stage 2 - Possible Categories:
  • Card Services (high confidence)
    Reasoning: Intent involves banking card services

Stage 3 - Selected Category:
  Category: Card Services
  Confidence: high
  Justification: Intent involves banking card services.

Stage 4 - Extracted Details:
  {
    "category": "Card Services",
    "card_type": "credit card",
    "card_last_4": "4532",
    "issue_type": "stolen",
    "urgency": "high"
  }

Stage 5 - Generated Response:
  I understand this is urgent and I'm here to help you right away. 
  I can help you with your credit card ending in 4532 issue. For your 
  security, I will immediately block your card to prevent any unauthorized 
  use. I can expedite a replacement card to your registered address, and 
  it will arrive within 3-5 business days. Would you also like me to set 
  up mobile wallet access so you can use your card immediately?
```

## 🧪 Testing

The script includes 8 test queries covering all categories:

```bash
Stage 1: Prompt Chaining to Break Down A Complex Task.ipynb
```

This will run the complete test suite and display results for each query.

### Test Cases

- ✅ Billing disputes
- ✅ Account opening requests
- ✅ Stolen/lost cards
- ✅ Login issues
- ✅ Statement requests
- ✅ Transaction inquiries
- ✅ Loan inquiries
- ✅ Card activation

## 🎓 Prompt Chain Design

### Stage 1: Interpret Intent
**Purpose:** Understand what the customer is trying to accomplish

**Prompt Template:**
```
Analyze the following customer query and identify their primary intent.
What is the customer trying to accomplish or what problem are they reporting?

Customer Query: "{customer_query}"

Provide a clear, concise interpretation of the customer's intent in 1-2 sentences.
```

### Stage 2: Map to Categories
**Purpose:** Identify all potentially relevant categories

**Key Feature:** Allows for ambiguous cases where multiple categories might apply

### Stage 3: Select Best Category
**Purpose:** Commit to a single definitive classification

**Key Feature:** Includes confidence scoring and justification

### Stage 4: Extract Details
**Purpose:** Pull out category-specific information

**Extracted Information:**
- Transaction amounts and dates
- Card types and numbers (last 4 digits)
- Time references
- Error messages
- Urgency indicators
- Account types

### Stage 5: Generate Response
**Purpose:** Create a personalized, actionable customer response

**Response Components:**
- Acknowledges concern
- Addresses specific issue
- Provides next steps
- Maintains professional tone

## 📈 Benefits

| Benefit | Description |
|---------|-------------|
| **Controllability** | Each stage can be tested and debugged independently |
| **Reliability** | Errors are contained and easier to fix |
| **Transparency** | Clear audit trail of decision-making |
| **Quality** | Focused subtasks produce better outputs |
| **Scalability** | Individual stages can be improved independently |

## 🔧 Technical Details

### Implementation
- **Language:** Python 3.7+
- **Dependencies:** None (standard library only)
- **Architecture:** Sequential prompt chaining
- **Design Pattern:** Functional programming with pure functions

### Code Structure
```
prompt-chain.py
├── interpret_intent()          # Stage 1
├── map_to_categories()         # Stage 2
├── choose_best_category()      # Stage 3
├── extract_details()           # Stage 4
├── generate_response()         # Stage 5
└── run_prompt_chain()          # Main orchestrator
```

## 📝 Assignment Context

This project was developed as part of a customer support system design assignment focusing on prompt chain engineering. The goal was to create a modular, transparent, and maintainable system for processing customer support queries.

**Assignment Requirements:**
- ✅ 5-stage prompt chain
- ✅ 8 support categories
- ✅ `run_prompt_chain()` function
- ✅ Returns list of intermediate outputs
- ✅ Comprehensive documentation

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

### Areas for Improvement
- Integration with actual LLM APIs (OpenAI, Anthropic)
- Multi-language support
- Sentiment analysis
- Priority/urgency scoring
- Integration with ticketing systems
- Analytics dashboard

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Lucylle Makachia**
- GitHub: [@LucylleMakachia](https://github.com/LucylleMakachia/Prompt-Chaining.git)
- Email: lucylemakachia@gmail.com

## 🙏 Acknowledgments

- Inspired by best practices in prompt engineering and chain-of-thought reasoning
- Built for educational purposes as part of the KodeCamp AI for Developer coursework
- Thanks to the prompt engineering community for insights on sequential chaining

## 📚 Resources

- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903)
- [Sequential Prompt Chaining Best Practices](https://docs.anthropic.com/claude/docs/prompt-chaining)

---

**⭐ Star this repository if you found it helpful!**

**📫 Questions?** Open an issue or reach out via email.

Last Updated: November 2025
