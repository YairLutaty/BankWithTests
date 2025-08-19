#  BankAccount – OOP with Unit Tests

This project demonstrates **unit testing in Python** using `unittest` on an OOP-based BankAccount class.
The focus is on **test structure, assertions, and error handling**.

#  Project Structure

```bash
.
├── main.py         # BankAccount class + custom exceptions
├── test_main.py    # Unit tests with unittest.TestCase
└── README.md

```

#  Requirements

- Python 3.10+

- Uses standard libraries: `unittest`, `logging`, `os`, `sys`

#  Quick Start

``` bash

# Clone repo
git clone https://github.com/YairLutaty/BankWithTests.git
cd BankWithTests

# Run tests
python -m unittest test_main.py

```
#  Test Covered

* **Initial state** - account opens with correct balance

* **Deposits** - increases balance

* **Withdrawals** - decreases balance when sufficient funds exist

* **Negative values** - raises NegativeAmountError

* **Overdraw attempts** - raises InsufficientFundsError


#  Key Takeaway

This project is a showcase of Python’s unittest framework:

- OOP-style test class (`unittest.TestCase`)

- `setUp()` method for reusable test fixtures

- Assertions for both **valid cases** and **exception handling**
