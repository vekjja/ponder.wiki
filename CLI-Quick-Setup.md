# Ponder Quick Setup
###### Setp-By-Step Guide to Setting up Ponder CLI

Ponder uses the OpenAI API for AI chat completion.  
API keys are required to communicate with the API.  

# Prerequisites
* Some familiaarity with your system's CLI terminal 
* [Golang](https://go.dev/doc/install) installed and available on your system


# Step-By-Step
### 1. Get an OpenAI API Key
  * Create an account with [OpenAI](https://platform.openai.com/signup)  
  * Login and head to your [User Settings Page](https://beta.openai.com/account/api-keys)  
  * Create a new API key and copy it

### 2. Install Ponder
  * `go install github.com/seemywingz/ponder`

### 3. Set Environment Variables
  * In a CLI terminal export your API Key
    * `export OPENAI_API_KEY="REPLACE WITH YOUR API KEY"`
    * Make sure to use your acrual API key

### 4. Ponder Something Interesting
  * In the same terminal instance give a prompt to ponder
    * `ponder chat -p "something interesting"`
