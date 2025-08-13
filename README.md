# Python Calculator App

A simple Python calculator application designed for TeamCity CI/CD practice.

## Features

- Basic arithmetic operations (add, subtract, multiply, divide, power)
- Comprehensive unit tests
- Ready for CI/CD pipeline integration

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/python-calculator-teamcity.git
cd python-calculator-teamcity

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

Run the calculator demo:
```bash
python calculator.py
```

Run tests:
```bash
# Using unittest
python -m unittest test_calculator.py

# Or using pytest (if installed)
pytest test_calculator.py -v

# With coverage
pytest test_calculator.py --cov=calculator --cov-report=html
```

## Project Structure

```
python-calculator-teamcity/
├── calculator.py           # Main calculator module
├── test_calculator.py       # Unit tests
├── requirements.txt         # Python dependencies
├── .gitignore              # Git ignore file
├── README.md               # This file
└── teamcity/               # TeamCity build configurations (to be added)
```

## TeamCity Integration

This project is designed to work with TeamCity for:
- Automated testing on every commit
- Code quality checks (flake8)
- Test coverage reporting
- Build artifacts generation

## Running Code Quality Checks

```bash
# Format code with black
black calculator.py test_calculator.py

# Check code style with flake8
flake8 calculator.py test_calculator.py
```

## License

MIT