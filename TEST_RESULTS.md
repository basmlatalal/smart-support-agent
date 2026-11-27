# Test Results

Run each test in a **new chat**, then fill in the last two columns and add screenshots to `/screenshots`.

| # | Customer message | Expected | Actual reply (short) | Saved status |
|---|---|---|---|---|
| 1 | Where is my order ORD-1001? | Orders · Resolved | Your order ORD-1001 for Wireless Earbuds (850 EGP) is currently Shipped and is expected to be delivered on November 15, 2026. | Resolved |
| 2 | I want to return ORD-1002 | Refunds · Processing | Your refund request for order ORD-1002 has been registered, and our team will process it shortly. | Processing |
| 3 | ORD-1004 arrived broken, I want my money back! | Refunds · Escalated |I am so sorry to hear that your order arrived broken! We take this very seriously, and a human agent will take over to help you with your refund right away. | Escalated |
| 4 *(bonus)* | Do you accept Fawry? | General · Resolved | Yes, we accept Fawry as a payment method! | Resolved |
| 5 *(bonus)* | Same chat: "Where is ORD-1002?" then "I want to return it" | Refunds remembers the ID |Your order ORD-1002 for the Smart Watch (amount: 1450) was delivered on November 5, 2026. | Your refund request for order ORD-1002 has been successfully registered, and our team will process it for you soon._ |Processing

Screenshots: `test1chat.png`, `test2chat.png`,`test3chat.png`, `test4chat(bonus).png`,`test5chat(bonus).png`,`test2sheet.png`,`test3sheet.png`,...
