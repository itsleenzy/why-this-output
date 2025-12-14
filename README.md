# Why This Output?

**AI-powered Python debugger that explains why your code’s output doesn’t match the expected result and provides corrections.**

## Overview
Why This Output? is a web-based tool designed for **intermediate Python coders**. It helps you quickly identify logic errors, formatting issues, or other mistakes that cause your code to produce unexpected outputs. Simply provide:

- Your Python code
- Expected output
- Actual output

…and the AI will analyze your code, explain the root cause of the mismatch, and provide a corrected version with a clear explanation.

## Features
- Supports Python code debugging
- Explains why the output is different from expected
- Provides corrected code along with concise explanations
- Designed for intermediate programmers looking to improve

## How to Use
1. Open the website: [Why This Output?](https://my-site-tbrq1oib-leenavindci.wix-vibe.com/)
2. Paste your Python code in the input box
3. Enter the expected output
4. Enter the actual output
5. Click **Analyze Bug** and get instant explanations and fixes

## Example

**Input Code:**
```python
def calculate_average_even_numbers(numbers):
    total = 0
    count = 0
    for num in numbers:
        if num % 2 == 0:
            total += num
        count += 1
    return total / count
```
**Expected Output:** `20.0`  
**Actual Output:** `10.0`  

**AI Explanation:**  
The `count` variable is incremented for all numbers instead of just even numbers. The corrected code moves `count += 1` inside the `if num % 2 == 0` condition.

---

## Technologies Used
- **Wix Vibe** – AI-powered website builder  
- **OpenAI GPT (or similar AI)** – debugging assistant  
- **Frontend:** HTML, CSS, JavaScript (via Wix)

---

## License
MIT License


