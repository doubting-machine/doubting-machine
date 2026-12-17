# Doubting-Machine
A machine that doubts everything.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What are your doubts, machine?" \
  | uvx doubting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install doubting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
doubting-machine -a multilogue.txt
```
Or:
```bash
doubting-machine multilogue.txt > response.txt
```
Or:
```bash
doubting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import doubting_machine
```
