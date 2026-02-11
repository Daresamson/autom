<img width="1366" height="768" alt="Screenshot (408)" src="https://github.com/user-attachments/assets/1789ccdb-d72b-4763-9239-9ab68f780674" />
# WhatsApp AI Sales Assistant Automation (n8n + OpenAI + Meta WhatsApp Cloud API)

## 📌 Project Overview
This project is a WhatsApp automation workflow built with **n8n** and integrated with **Meta WhatsApp Cloud API** and **OpenAI** to automatically respond to customers like a real sales representative.

The automation was designed for a leather footwear brand located in **Akure (FUTA), Ondo State, Nigeria**, and it can handle customer enquiries such as:
- Price requests
- Catalogue requests
- Delivery questions
- Payment details
- Order information (size, color, design, location)

This project is part of my automation journey, and I am documenting it to show my progress and troubleshooting experience while learning workflow automation.

---

## 🚀 Features
- Automatically replies to incoming WhatsApp messages
- AI-powered responses using OpenAI
- Business prompt customization (local Nigerian seller tone)
- Sends catalogue link when requested
- Provides pricing guidance (₦15,000 upward)
- Confirms nationwide delivery availability
- Shares payment details (OPay)
- Maintains conversation context with memory buffer

---

## 🛠 Tools & Technologies Used
- **n8n**
- **Meta WhatsApp Cloud API**
- **WhatsApp Business Account**
- **OpenAI API**
- **LangChain Agent Node**
- **Webhook Trigger**
- **Memory Buffer Window**

---

## 📂 Workflow Architecture
The automation workflow follows this structure:

**WhatsApp Trigger → AI Agent → Send Message**

Additional connections:
- **OpenAI Chat Model → AI Agent**
- **Memory Buffer → AI Agent**

---

## 📝 Step-by-Step Setup Documentation

### Step 1: Create Meta Developer Account
1. Go to Meta Developers platform
2. Create a Meta developer account
3. Create a new application
4. Select **Business** as the app type

**Challenge Faced:**  
I faced a Meta verification issue during setup. To continue, I created another new Facebook account and restarted the process.

---

### Step 2: Setup WhatsApp Cloud API
1. Inside the Meta Developer dashboard
2. Add **WhatsApp** product to your app
3. Create a WhatsApp Business Account (WABA)
4. Generate an access token (temporary token for testing)
5. Copy the following details:
   - **Phone Number ID**
   - **WhatsApp Business Account ID**

---

### Step 3: Add and Verify WhatsApp Number
1. Add your WhatsApp business number
2. Verify the number using OTP
3. Confirm the number is active and can send/receive messages

---

### Step 4: Configure Webhooks
1. Go to **WhatsApp > Configuration** in Meta dashboard
2. Scroll to **Webhooks**
3. Add your webhook callback URL (from n8n)
4. Add verify token
5. Subscribe to this event:
   - `messages`

**Challenge Faced:**  
After workflow setup, the automation showed successful execution but WhatsApp messages were not delivering. This was later resolved after debugging the webhook and message subscription configuration.

---

### Step 5: Setup n8n Workflow
1. Open your n8n instance
2. Create a new workflow
3. Add the following nodes:

#### Node 1: WhatsApp Trigger
- This listens for incoming WhatsApp messages.

#### Node 2: OpenAI Chat Model
- Select GPT model (example: `gpt-5-mini`)
- Connect your OpenAI credentials.

#### Node 3: AI Agent (LangChain Agent Node)
- Add a system prompt to make the bot respond like a Nigerian shoe seller.
- Include business details such as:
  - Price: ₦15,000 upward
  - Location: Akure FUTA, Ondo State
  - Delivery: Nationwide delivery across Nigeria
  - Production time: 2–5 days
  - Catalogue link
  - Payment account details

#### Node 4: Memory Buffer Window
- Stores recent conversation context.
- Context window length: 10

#### Node 5: Send Message
- Sends the AI response back to WhatsApp customer.

---

### Step 6: Connect the Nodes
Connect your workflow in this order:

1. **WhatsApp Trigger → AI Agent**
2. **AI Agent → Send Message**
3. **OpenAI Chat Model → AI Agent**
4. **Memory Buffer → AI Agent**

---

### Step 7: Activate and Test
1. Activate the workflow in n8n
2. Send a WhatsApp message to your business number
3. Confirm the bot replies automatically

---

## 🧩 Troubleshooting & Challenges Faced

### Issue 1: Meta Verification Problem
Meta verification caused delays in my setup process.

**Solution:**  
I created a new Facebook developer account and restarted the WhatsApp Cloud API setup.

---

### Issue 2: Webhook and Message Delivery Blocker
Even after successful automation runs, I noticed I was not receiving messages on WhatsApp.

**Solution:**  
- Verified webhook subscription to `messages`
- Confirmed callback URL was correct
- Confirmed correct Phone Number ID was used
- Retested until delivery worked successfully

---

## ✅ Final Result
At the end of this project:
- Incoming WhatsApp messages successfully triggered the workflow
- AI agent generated business-like replies automatically
- Replies were delivered correctly back to the customer WhatsApp line

This automation is now working as a WhatsApp AI sales assistant.

---

## 🔮 Future Improvements
- Store customer orders in Google Sheets or database
- Add order tracking and order confirmation system
- Add product recommendation feature
- Add admin notifications for serious buyers
- Add customer segmentation (new vs returning)

---

## 📌 Workflow Export
The full n8n workflow export is available in this repository:

📄 `workflow.json`

---

## 👤 Author
**Oyedokun Damilare**  
📍 Akure (FUTA), Ondo State, Nigeria  
📞 WhatsApp: +2348163319574

---
