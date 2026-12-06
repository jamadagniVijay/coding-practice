# fraud-detection Makefile

.PHONY: setup data train test clean all

all: setup data train test

setup:
	python3 -m venv mlops-venv && mlops-venv/bin/pip install -r requirements.txt

data:
	mlops-venv/bin/python3 src/data/process_data.py

train:
	mlops-venv/bin/python3 src/models/train.py

test:
	mlops-venv/bin/pytest tests/

clean:
	find . -type d -name "__pycache__" -exec rm -rf {} +
	rm -rf .pytest_cache
	rm -rf models/*
