# Ex.no.8-Building-a-Simple-College-Admission-Chatbot
## Aim :
 To design, implement and test a simple rule-based chatbot in Python that answers frequently asked questions related to college admissions, such as courses offered, eligibility criteria, fees, application process, required documents, important dates, hostel facilities and contact details.
### Introduction
A chatbot is a software application that simulates a conversation with a human user, typically through text. A rule-based (or pattern-matching) chatbot works by comparing the user's message against a predefined set of keywords or patterns and returning a suitable pre-written response. It does not require large training datasets or heavy computation, which makes it an easy and beginner-friendly starting point for understanding how conversational AI systems are built. In this experiment, a College Admission Chatbot is developed to act as a virtual help-desk assistant that instantly answers common queries asked by prospective students.
### Procedure

### Step 1: Import the Required Library

Import the regular expression library to identify keywords in user input.

```python
import re
```

### Step 2: Create the Knowledge Base

Create a dictionary containing keywords and corresponding responses for different college admission queries.

```python
faq = {
    ("hi", "hello"): "Welcome to the College Admission Help Desk!",
    ("visit", "campus"): "Campus tours can be arranged through the admission office.",
    ("lateral", "diploma"): "Diploma graduates can apply for second-year admission.",
    ("entrance", "exam"): "Entrance requirements depend on the selected programme.",
    ("internship", "internships"): "Internship assistance is provided through the placement cell.",
    ("installment", "installments"): "Contact the accounts department for installment options.",
    ("branch", "change"): "Branch changes depend on seat availability.",
    ("research", "laboratories"): "Specialised laboratories are available for student projects.",
    ("club", "clubs"): "Technical, cultural, literary and sports clubs are available.",
    ("placement", "training"): "Aptitude and technical interview training are provided.",
    ("cancel", "refund"): "Cancellation follows the college refund policy.",
    ("thanks", "thank"): "Happy to help!",
    ("bye", "exit"): "Goodbye! Wishing you a successful academic journey."
}
```

### Step 3: Define the Chatbot Response Function

Convert the user input into lowercase words, match them with the knowledge base, and return the corresponding response. If no keyword matches, return a default response.

```python
def chatbot(question):
    words = re.findall(r'\w+', question.lower())

    for keywords, answer in faq.items():
        if any(word in words for word in keywords):
            return answer

    return "Sorry, please ask a question about college admissions."
```

### Step 4: Create Sample Queries

Define a list of sample questions to test the chatbot's responses.

```python
questions = [
    "Hello",
    "Can I visit the campus?",
    "Is lateral entry available?",
    "Is an entrance exam compulsory?",
    "Are internships provided?",
    "Can I pay in installments?",
    "Can I change my branch?",
    "Are there research laboratories?",
    "What clubs are available?",
    "Is placement training available?",
    "Can I cancel my admission?",
    "Thank you",
    "Bye"
]
```

### Step 5: Test the Chatbot

Run the sample questions through the chatbot and display the responses.

```python
print("--- Running Sample Queries ---")

for q in questions:
    print("You:", q)
    print("Bot:", chatbot(q), "\n")
```

### Step 6: Implement Interactive Conversation

Allow the user to enter questions and receive responses continuously. Terminate the conversation when the user enters 'bye' or 'exit'.

```python
print("--- College Admission Chatbot ---")
print("Type 'bye' to exit")

while True:
    q = input("You: ")
    print("Bot:", chatbot(q))

    if q.lower().strip() in ["bye", "exit"]:
        break
```
### Sample Conversation Output 

<img width="1907" height="1031" alt="image" src="https://github.com/user-attachments/assets/62658164-e04a-4dd0-aa68-45be85ad9847" />



OUTPUT LINK: https://colab.research.google.com/drive/104O9HzTbdlcDudc5Bv2EiWo0LvPIUoFK?usp=sharing


## Conclusion
Thus, a simple rule-based College Admission Chatbot was successfully designed, implemented and tested using Python. The chatbot uses a keyword/pattern-based knowledge base to identify the intent behind a user's question and responds with an appropriate, pre-defined answer covering courses, eligibility, fees, application process, documents, dates, hostel and contact information. The experiment demonstrates the fundamental building blocks — knowledge base design, intent matching and response generation — on which more advanced NLP-based and AI-based chatbots are built.
