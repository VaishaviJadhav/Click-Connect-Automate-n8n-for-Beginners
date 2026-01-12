# Click-Connect-Automate-n8n-for-Beginners
Beginner-friendly n8n workshop with hands-on projects and AI automation
### Table of Contents

- Introduction
- Steps to install
- Key Nodes in n8n
- Daily quotes in mail (Project 1)
- Using n8n to make slides (Project 2)
- Conclusion

# Introduction

### What is n8n?

**n8n** (pronounced "n-eight-n" or "nodemation") is an open-source, low-code workflow automation platform that lets you visually connect apps, services, and data through a node-based interface. Think of it as a digital assistant that handles repetitive work by scheduling tasks, moving data between systems, and triggering actions automatically—without requiring advanced programming knowledge.

### Why should we learn it?

1. **Drag-and-Drop = No Coding Needed**

n8n lets you build automations by dragging little boxes (called nodes) and connecting them—like playing with Lego blocks.

2. **Connects All Your Favorite Apps**

n8n works with Google Sheets, Slack, Gmail, Twitter, Notion, Discord—pretty much everything you already use.

3. **Works with AI** 

n8n has special AI nodes that can summarize articles, answer questions, or generate content right inside your workflows.

4. **Free Forever**

The self-hosted version is completely free with no limits. No "free tier" that stops working when you need it most.

### Real World Use:

Companies across industries use n8n to connect their apps and save time on boring, repetitive work.

- **Delivery Hero** (food delivery giant): Built one workflow that saved **200 hours per month** by automating IT operations like server monitoring and alerts.
- **SaaS startups**: When someone signs up, n8n automatically assigns them to the right sales rep, updates the CRM, and sends personalized welcome emails—in minutes instead of hours.
- **E-commerce stores**: New order comes in → n8n updates inventory, creates invoices, emails customers, and notifies the warehouse team—all automatically.
- **FinTech companies** (like TMNZ): Use n8n + AI to analyze customer messages, predict issues, and trigger the right support actions.

# Steps to Install n8n

there are 7 ways to go about this, but the simplest one, which works on both Windows and macOS and does not require any credit card is :

### **Step 1: Install Node.js**

Download from here:

https://nodejs.org/en/download/prebuilt-installer

Choose:

✔ Windows/Mac Installer (LTS version)

After installation, open **Command Prompt** or **PowerShell** and check:
```python
   node -v
   npm -v
```
### **Step 2: Install n8n globally**

Run:

```
npm install -g n8n
```
NOTE: This will take a few minutes.
### **Step 3: Start n8n**

Just run:

```
n8n
```

This starts a local server.

<img width="1920" height="1011" alt="image" src="https://github.com/user-attachments/assets/fadd471b-36b7-468e-9f87-359de1542360" />

## Key Nodes of n8n

**Essential n8n Nodes for Basic Knowledge**

### **TRIGGER NODES** (What starts your workflow)

1. **Manual Trigger** - Test workflows by clicking "Execute"
2. **Schedule Trigger** - Run automatically (daily, hourly) using Cron
3. **Webhook Trigger** - Receive data from external apps in real-time
4. **Form Trigger** - Create simple web forms to collect data

### **DATA TRANSFORMATION NODES** (Change/clean data)

1. **Edit Fields (Set Node)** - Add, remove, or change data fields
2. **Code Node** - Write custom JavaScript for complex logic
3. **Filter Node** - Keep only data that matches conditions
4. **Split Out Node** - Turn arrays/lists into individual items
5. **Aggregate Node** - Combine multiple items back into arrays
6. **Merge Node** - Combine data from different branches

### **FLOW CONTROL NODES** (Logic & decisions)

1. **IF Node** - Simple yes/no decisions ("if this, then that")
2. **Switch Node** - Multiple conditions (like switch-case)
3. **Wait Node** - Pause workflow (delays, throttling)

### **CORE ACTION NODES** (Do the actual work)

1. **HTTP Request Node** - Connect to any API (GET/POST data)
2. **Google Sheets Node** - Read/write spreadsheets

### **AI NODES**

1. **AI Agent Node** - Connect to ChatGPT, Claude, local LLMs
2. **Summarize Node** - AI-powered text summarization

# Project 1 (A workflow which sends daily Quotes to mail via API)

### **1. Schedule Trigger Node**

- **Purpose**: Starts the workflow automatically at a specific time each day
- **Configuration**: Set to run daily at 9:00 AM using Cron expression (e.g., **`0 9 * * *`**)
- **Why it's beginner-friendly**: Visual time picker makes scheduling intuitive without understanding Cron syntax

### **2. HTTP Request Node**

- **Purpose**: Fetches data from external APIs—in this case, a random inspirational quote
- **Configuration**:
    - Method: GET
    - URL: **`https://zenquotes.io/api/random`**
    - No authentication required (perfect for beginners)
- **What they learn**: How to make API calls and receive JSON responses

### **3. Gmail Node (Communication)**

- **Purpose**: Sends the formatted quote to your email or Slack channel
- **Configuration Options**:
    - **Gmail**: Requires Google OAuth credentials, sends email with subject "Daily Inspiration"

### Detailed steps and configuration for executing Project 1

Step 1: Click on the + button on the screen

Step 2: “Search for Schedule trigger”

    <img width="512" height="447" alt="image" src="https://github.com/user-attachments/assets/da36ee46-f292-42a9-bc5d-a437a006dd0b" />
Select the following configurations:

<img width="1024" height="545" alt="image" src="https://github.com/user-attachments/assets/bf1ae5bb-08a2-4aec-843d-328bf4b0eadc" />
Step 3: Click ‘+’ and search ‘HTTP Request’, and select the following configurations

Method: Get

URL: https://zenquotes.io/api/random
and click on “Execute step.”


<img width="1920" height="1006" alt="image" src="https://github.com/user-attachments/assets/a37eed2c-e3df-4e63-a052-d7e944e8f3b0" />

Step 4: Add a Gmail node (Send a message) → Select Credentails → Create new Credentials

<img width="1920" height="999" alt="image" src="https://github.com/user-attachments/assets/9b1ae307-f7cd-4f74-954a-95924845882f" />

Step 5: Go to Google Cloud Console website 

Step 6: Click on “Go to Console”

Step 7: Select on the top left side , and click on “Create new Project”. And create a new project

Step 8: Search for “Gmail API” and enable it.

<img width="1920" height="981" alt="image" src="https://github.com/user-attachments/assets/00ccc45a-254b-40fe-9577-c823836be7cd" />

Step 9: Go to OAuth consent screen and click on “Get Started”

<img width="1418" height="704" alt="image" src="https://github.com/user-attachments/assets/7e8aacb4-310f-45df-af2d-faa2bc52d773" />

Step 10: Fill in the ‘App Info’, Audience= External

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/0635382e-49fd-4fa1-8b72-5bacfb6a23c5" />

Step 11:  Click on “Create OAuth client”. Set Application Type= Web Application


<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/2637b56a-2445-4574-a945-52f3b7b5c70c" />

Step 12: Add “Authorized redirect URIs”. Copy the URL from n8n and paste here and select create.

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/0ddbfb5c-f863-4704-ac1e-920de096a397" />

Step 13: Copy the Client ID and paste on n8n

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/4f6e00e6-33ba-4127-98a8-24785aea8df2" />

Step 14: Go to Data Acess Page → Add or remove scopes → Add all Gmail-related permissions→ Update → Save


<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/2db435f4-ca47-4c79-b0af-5844a7f872c1" />

Step 15: Go to Audience Tab → Scroll → Add Users → Enter email → Save

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7192e08c-be56-49d2-926a-9ff7a5a64b54" />

Step 16: Go back to Clients Tab → Scroll → Copy the Secret key and paste it in n8n. And Signin with google

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fd438cd9-bd88-4b1b-aaaf-d5e0524fafb6" />

Step 17: Set the configuration as follows:
      To: Your email
      Subject: 🌟 Daily Inspiration - {{ $json.a }}
      Email type: HTML
      Message: 
      <h2>🌟 Quote of the Day</h2>

<blockquote style="font-size: 18px; color: #555; padding: 20px; border-left: 4px solid #3498db;">
{{ $json.q }}
</blockquote>

<p><strong style="color: #2c3e50;">— {{ $json.a }}</strong></p>

<hr style="border: 1px solid #eee;">

<p style="color: #7f8c8d; font-size: 14px;">
Powered by n8n Automation ✨
</p>

Step 17: Set the configuration as follows:
      To: Your email
      Subject: 🌟 Daily Inspiration - {{ $json.a }}
      Email type: HTML
      Message: 
      <h2>🌟 Quote of the Day</h2>

<blockquote style="font-size: 18px; color: #555; padding: 20px; border-left: 4px solid #3498db;">
{{ $json.q }}
</blockquote>

<p><strong style="color: #2c3e50;">— {{ $json.a }}</strong></p>

<hr style="border: 1px solid #eee;">

<p style="color: #7f8c8d; font-size: 14px;">
Powered by n8n Automation ✨
</p>

Step 18: Save and Activate workflow


# Project 2 (A workflow that organizes content into slide presentations and edits Google Slides.)

### **1. Manual Trigger Node**

- **Purpose**: Receives article URLs or text content in real-time via HTTP POST requests
- **Configuration**:
    - Method: POST
    - Generates a unique webhook URL automatically
    - Accepts JSON payload with fields like **`url`** or **`content`**

### **2. HTTP Request Node**

- **Purpose**: Fetches the full webpage content from the provided URL
- **Configuration**:
    - Method: GET
    - URL: Use expression **`{{$json.url}}`** to pull from webhook data
    - Returns HTML content

### **3. Code Node (Text Preprocessing)**

- **Purpose**: Clean and prepare text for AI—remove extra whitespace, limit length, format properly
- **Configuration**: JavaScript to:
    - Trim whitespace
    - Limit to 3000 characters (avoid token limits)
    - Remove special characters if needed

### **4. Gemini Chat Node**

- **Purpose**: Generate structured outputs—presentation title, introduction, and key takeaways
- **Configuration**:
    - Model: GPT-3.5-turbo or GPT-4
    - Prompt: "Based on this summary, create a presentation title (max 60 chars), a 2-sentence introduction, and 3 key takeaways. Return as JSON with fields: title, intro, takeaways (array)"
    - Output format: JSON mode for structured data

### **5. Google Slides API Node**

- **Purpose**: Programmatically creates a new presentation and populates it with content
- **Configuration**:
    - **Operation 1**: Create Presentation (generates new slide deck)
    - **Operation 2**: Add Title Slide (maps AI-generated title and intro)
    - **Operation 3**: Add Content Slides (loops through key takeaways, one per slide)
    - **Operation 4**: Add Conclusion Slide (summary of main points)


### Detailed Steps for Execution

Step 1 : Add a Manual Trigger Node on n8n

Step 2: Enable Google Slides API from on the Google console page

Step 3: Add a Google Slides node (Create a Presentation) on n8n with your chosen title

Step 4: Select any Wikipedia Article and copy the exact name from the header


<img width="1902" height="670" alt="image" src="https://github.com/user-attachments/assets/5bb74c7c-9665-4e36-b2f6-bf7e143f0946" />

Step 5: Add a HTTP Request node with these configurations:
Method : GET
URL : [https://en.wikipedia.org/w/api.php?action=query&prop=extracts&explaintext=true&format=json&titles=](https://en.wikipedia.org/w/api.php?action=query&prop=extracts&explaintext=true&format=json&titles=Artificial_intelligence)article_name 
you will get this output :

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a07780ad-044b-49c0-b1ec-c9ef668c0bb4" />

Step 6: Add a Code node (JavaScript) and paste the following code. The purpose is to extract only the content from the previous node :

```python
// Because the response is an array
const response = $input.first().json;

// Navigate to pages
const pages = response.query.pages;

// Get the dynamic page ID
const pageId = Object.keys(pages)[0];

// Extract the article text
const articleText = pages[pageId].extract;

// Safety check
if (!articleText) {
  throw new Error("Article text not found");
}

return {
  articleText
};
```
Now we have to add the Gemini model node for summarizing the content, for which we will require the Gemini API key.

Step 7: Go to aistudio.google.com

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b2a3f146-f769-4e72-9a49-0c529e3a70b3" />

Step 8: Go to the Get API key tab and generate an API key.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/024c67b8-aadb-4a30-b54c-488160115a5d" />

Step 9: Add that API key to the Gemini Node (Message a Model) Credentials

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/df72d214-b7dc-43c7-b2c3-03d94aae0a3f" />

Step 10: Select the model= gemini-2.5-flash
and paste this in the prompt section:

```python
You are an expert presentation creator.


Convert the following article into PowerPoint slide content.

Rules:
- Create 6–8 slides
- Each slide must have:
  - A clear slide title
  - 3–5 concise bullet points
- Each bullet should be short and simple
- Use beginner-friendly language
- No paragraphs
- No emojis
- No markdown
- Do not use JSON

Format the output EXACTLY like this:

Slide 1: <Title>
- bullet
- bullet
- bullet

Slide 2: <Title>
- bullet
- bullet
- bullet

(continue…)

Article content:
{{$json.articleText}}
```

Step 11: Add a JS code node to split the content into proper slide content

```python
const text = $json.content.parts[0].text;

// Split slides
const rawSlides = text.split(/\n\nSlide \d+:/);

// Handle first slide title properly
rawSlides[0] = rawSlides[0].replace(/^Slide \d+:\s*/, "");

// Build slide objects
const slides = rawSlides.map(slide => {
  const lines = slide.split("\n").filter(l => l.trim() !== "");

  const title = lines[0].trim();

  const bullets = lines
    .slice(1)
    .map(b => b.replace("- ", "").trim());

  return {
    title,
    bodyText: bullets.join("\n") // ✅ JOIN BULLETS HERE
  };
});

// Return one item per slide (n8n-friendly)
return slides.map(s => ({ json: s }));
```

Step 12: Add a Loop Over Node for parsing one item at a time.

Step 13: Add a Code node to give the Slide information to google slideGoogle.

```python
// Get input data
const title = $input.first().json.title || "Default Title";
const bodyText = $input.first().json.bodyText || "Default Body";

// Generate unique IDs
const slideId = `slide_${$execution.id}_${$runIndex}`;
const titleBoxId = `titleBox_${$execution.id}_${$runIndex}`;
const bodyBoxId = `bodyBox_${$execution.id}_${$runIndex}`;

// Build the requests array
const requests = [
  {
    createSlide: {
      objectId: slideId,
      slideLayoutReference: {
        predefinedLayout: "BLANK"
      }
    }
  },
  {
    createShape: {
      objectId: titleBoxId,
      shapeType: "TEXT_BOX",
      elementProperties: {
        pageObjectId: slideId,
        size: {
          height: { magnitude: 100, unit: "PT" },
          width: { magnitude: 600, unit: "PT" }
        },
        transform: {
          scaleX: 1,
          scaleY: 1,
          translateX: 50,
          translateY: 50,
          unit: "PT"
        }
      }
    }
  },
  {
    insertText: {
      objectId: titleBoxId,
      insertionIndex: 0,
      text: title
    }
  },
  {
    createShape: {
      objectId: bodyBoxId,
      shapeType: "TEXT_BOX",
      elementProperties: {
        pageObjectId: slideId,
        size: {
          height: { magnitude: 300, unit: "PT" },
          width: { magnitude: 600, unit: "PT" }
        },
        transform: {
          scaleX: 1,
          scaleY: 1,
          translateX: 50,
          translateY: 180,
          unit: "PT"
        }
      }
    }
  },
  {
    insertText: {
      objectId: bodyBoxId,
      insertionIndex: 0,
      text: bodyText
    }
  }
];

// Return formatted output
return [
  {
    json: {
      requests: requests
    }
  }
];
```

Step 14 : Add the HTTP Request to send our content to google slide node with the following configurations:
Method: POST
URL: [https://slides.googleapis.com/v1/presentations/](https://slides.googleapis.com/v1/presentations/){{$node["Create a presentation"].json.presentationId}}:batchUpdate


# Conclusion

Some useful videos:
https://youtu.be/Fy1UCBcgF2o?si=s4uyTtzYnFVa7TEM
https://youtu.be/kGz6P60aTww?si=hGyPhDhwOavOT1TD

