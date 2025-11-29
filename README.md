# Description
Factor-Prompt is the service that queries parameter data and creates needed prompts to extract/generate/summarize 
documents collaborating with Factor-LLM for the call to LLM APIs.  

## Set up
* If the IDE does not do it for you, create a virtual env: python3 -m venv .venv
* Activate virtual env: source .venv/bin/activate
* Install: pip install -r requirements.txt --index-url=https://pypi.org/simple

## Run
Run the app: ```python app.py```

## Usage
The call to extract text from a PDF file, given the identifier of a process:

```
curl --location 'http://127.0.0.1:5000/extract' \
--form 'file=@"/path/to/file/filename.pdf"'
```
