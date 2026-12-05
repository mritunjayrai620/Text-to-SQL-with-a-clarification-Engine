# Text-to-SQL-with-a-clarification-Engine
The problem is that natural language is often ambiguous or underspecified. A plain Text-to-SQL system will guess, and a wrong guess produces a confident but incorrect answer. A clarification engine detects ambiguity and asks the user a follow-up question before generating SQL.

SCHEMA = """
Table: customers(customer_id, name, city, country)
Table: orders(order_id, customer_id, total_amount, order_date)
Table: products(product_id, name, price, category)
"""

You are a SQL assistant. Given schema and user query,
Return JSON:
{
  "is_ambiguous": true/false,
  "ambiguity_type": "column / time / entity / aggregation / none",
  "clarification_question": "...",
  "options": ["Option A", "Option B"],
  "confidence": 0.0 to 1.0
}
User Query: "Show top customers last month"
