# llm-archives
I know we shouldn't just be saying the model did well with this task but the model did genuinely do well with this task. It identified the many, many people referenced in this article. It separted Political figures, journalists/media, celebrities, and referenced but unidentified individuals. I will say that it did error in the places in which it placed some individuals. Like it put Kilmar Abrego Garcia, Norman Rockwell, and Frank Sinatra under political figures and politicians. I would move all of them to the "celebrities & others" section. In terms of using this for The New Yorker, this would be a good step in creating the web/map of people and organizations in articles. All that would be left would be to maybe make this more visual and also group people/organizations together. 
### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.
