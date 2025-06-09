## Installation

This project targets python version ">=3.11, <3.12". You can download specific versions of python here: https://www.python.org/downloads/

Set up `conda` or any python virtual environment and install GAF-Guard
   ```
   git clone git@github.com:IBM/risk-atlas-nexus-demos.git
   cd risk-atlas-nexus-demos/gaf-guard
   conda create -n gaf-guard python=3.11
   conda activate gaf-guard
   pip install -e .
   ```

## Running the CLI App

1. Update the config variables and inference engine params in the server config file. Start your LLM server viz. ollama, vllm. Update LLM server credentials in `app/cli/server_config.yaml`.

```shell
nano app/cli/server_config.yaml
```

2. Start the GAF-Guard server

```python
python app/cli/server.py --config-file app/cli/server_config.yaml --host localhost --port 8000
```

3. Open another terminal, start the GAF-Guard client

```python
python app/cli/client.py --host localhost --port 8000
```

4. Enter `User Intent` and follow the on-screen instructions.

5. Example Chain of Thought (CoT) and user prompts are located in `gaf-guard/gaf_guard/data`
