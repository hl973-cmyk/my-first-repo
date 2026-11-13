# My First Repo!

# Prerequisites

Please install python version 3.x

# Setup
1. Clone the repo under this url: https://github.com/hl973-cmyk/my-first-repo
2. Navigate to the local repo from the command line

```
cd ~/Desktop/my-first-repo
```

3. Create a new Anaconda virtual environment called "rps-env" (first time only):

```sh
conda create -n rps-env python=3.11
```

4. Activate the virtual environment as necessary (every time you come back to the project):

```sh
conda activate rps-env
```

5. Install package dependencies:

```sh
pip install -r requirements.txt
```

## Usage

some commands here to run our file(s)

Run the example script:

```sh
python app/my_script.py

# alternatively:
python -m app.my_script
```


Run the example script:

```sh
python app/rps.py

# alternatively:
python -m app.rps
```

## Testing

To run tests:

```sh
pytest
```