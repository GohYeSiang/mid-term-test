## Bug #1: [it missing the "load_dotenv()"]

**Error/Issue Observed:**
[No Google API key found, so can't proceed the code]

**LLM Assistance Used:**
[LLM just say "you haven't load the AI API KEY", and then I notice there don't have load_dotenv() to provide the API KEY]

**Root Cause:**
[Doesn't provide the API KEY, so "if not os.getenv("GOOGLE_API_KEY"):" end the session]

**Fix Applied:**
[Add: load_dotenv()]


**Verification:**
[the "if not os.getenv("GOOGLE_API_KEY"):" doesn't end the sessioin ]




## Bug #2: [the "run_mock_demo" in the "if not os.getenv("GOOGLE_API_KEY"):"]

**Error/Issue Observed:**
["run_mock_demo" this function doesn't exist]

**LLM Assistance Used:**
[LLM observed that it can't found any function named 'run_mock_demo']

**Root Cause:**
[the function doesn't exist]

**Fix Applied:**
[Delete the line]


**Verification:**
[the vs code no error report (before the line has yellow line highlight it)]




## Bug #3: [the conversationRouter() in demo.py is lack of the parameter]

**Error/Issue Observed:**
[the conversationRouter(llm) only has one parameter, but it need two parameters]

**LLM Assistance Used:**
[LLM notice that in router.py, It declare that it need two parameters, but in demo.py, it only pass one parameter]

**Root Cause:**
[lack of one parameter in conversationRouter()]

**Fix Applied:**
[Before: router = ConversationRouter(llm)]
[After: router = ConversationRouter(llm, tools)]


**Verification:**
[the terminal doesn't report error]



## Bug #4: [the tools in demo.py only has FakeNewsSearchTool()]

**Error/Issue Observed:**
[AI can't answer correctly]

**LLM Assistance Used:**
[nope, just directly found out]

**Root Cause:**
[AI only can use one tool which is FakeNewsSearchTool(), so it can't answer the user other question but fake news ]

**Fix Applied:**
[Before:tools = [ FakeNewsSearchTool()]]
[After: tools = [ FakeNewsSearchTool(),FakeWeatherSearchTool(), FakeCalculatorTool()]]


**Verification:**
[The AI able to answer other question correctly]



## Bug #5: [the FakeCalculatorTool function has problem]

**Error/Issue Observed:**
[the calculation result always 1 greater]

**LLM Assistance Used:**
[LLM found out that in FakeCalcalatorTool has '+1' in the code]

**Root Cause:**
[the result that return has +1 at the end of the line, so cause the result is always 1 greater]

**Fix Applied:**
[Before: result = eval(expression) +1]
[After: result = eval(expression)]


**Verification:**
[the calculation part is no 1 greater anymore]



##Bug#6 ?? [the 'this prompt is correct' in router.py (I tried don't change this part, but the AI can't answer correctly until changed the prompt)]

**Error/Issue Observed:**
[The AI express that it doesn't know what to do, It want more specific prompt]

**LLM Assistance Used:**
[AI notice the prompt need to change and then give the better prompt]

**Root Cause:**
[AI doesn't what to do based on the prompt]

**Fix Applied:**
[Before:  template='this prompt is correct']
[After: template="""Extract the main parameter from the user query for the specified tool.

    Query: {query}
    Tool Description: {tool_description}

    Return only the main parameter/argument needed for this tool."""
        )]

**Verification:**
[the AI can answer just like 'README.md' required]