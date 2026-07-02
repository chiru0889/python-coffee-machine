# ☕ Python Coffee Machine Simulator

A realistic coffee machine simulator built with Python that manages resources, processes payments, calculates change, and prepares different types of coffee drinks. This project demonstrates practical OOP and resource management concepts.

## ✨ Features

- **Multiple Beverages**: Espresso, Latte, Cappuccino with different recipes
- **Resource Management**: Tracks water, milk, coffee, and cups
- **Payment Processing**: Accepts coins and calculates change
- **Order Fulfillment**: Prepares drinks based on available resources
- **Status Reports**: Check machine status and ingredient levels
- **Error Handling**: Handles insufficient funds, low resources, and invalid inputs

## 🎯 Key Highlights

- Object-oriented design with multiple classes
- Real-world simulation logic
- Financial transaction management
- Resource inventory system
- User-friendly interface

## 🛠️ Tech Stack

- **Language**: Python 3.x
- **Concepts**: Classes, Objects, Dictionaries, Loops, Conditionals
- **Design Pattern**: Object-Oriented Programming (OOP)

## 📋 Prerequisites

- Python 3.6 or higher
- No external dependencies (uses only standard library)

## 🚀 Installation & Usage

### 1. Clone Repository
```bash
git clone https://github.com/chiru0889/python-coffee-machine.git
cd python-coffee-machine
```

### 2. Run the Program
```bash
python coffee_machine.py
```

### 3. Using the Coffee Machine

When the program runs, you'll see a menu:

```
$ python coffee_machine.py

Welcome to the Coffee Machine!
What would you like? (espresso/latte/cappuccino/check_resources/turn_off)
```

**Available Commands:**
- `espresso` - Make espresso ($1.50)
- `latte` - Make latte ($2.50)
- `cappuccino` - Make cappuccino ($3.00)
- `check_resources` - View ingredient levels
- `turn_off` - Shut down the machine

## 💻 How It Works

### 1. Coffee Recipes
Each drink has specific ingredient requirements:

| Drink | Water | Milk | Coffee | Price |
|-------|-------|------|--------|-------|
| Espresso | 50ml | 0ml | 18g | $1.50 |
| Latte | 200ml | 150ml | 24g | $2.50 |
| Cappuccino | 250ml | 100ml | 24g | $3.00 |

### 2. Payment System
- Machine accepts coins: $0.25, $1.00, $5.00
- Calculates total payment
- Verifies sufficient funds
- Returns change

### 3. Resource Management
- Checks ingredient availability
- Deducts resources after drink preparation
- Warns when resources are low
- Restocks capabilities

## 📂 Project Structure

```
python-coffee-machine/
├── coffee_machine.py    # Main program
├── menu_data.py        # (Optional) Menu definitions
├── money_machine.py    # Payment processing
├── coffee_maker.py     # Drink preparation logic
├── README.md           # Documentation
└── .gitignore         # Git configuration
```

## 🏗️ Program Architecture

### CoffeeMachine (Main Class)
- Coordinates overall operation
- Manages user interactions
- Controls flow

### CoffeeMaker
- Stores ingredient levels
- Prepares drinks
- Manages recipes

### MoneyMachine
- Processes payments
- Validates transactions
- Calculates change

### Menu
- Defines available drinks
- Stores prices and recipes
- Provides menu data

## 📝 Example Usage

```python
# Sample interaction
Welcome to the Coffee Machine!
What would you like? (espresso/latte/cappuccino/check_resources/turn_off)
$ latte

Please insert coins (quarters/dimes/nickels/pennies):
$ 2  # 2 dollars worth of coins

Thank you! Here's your latte ☕
Change: $0.50

Current Resources:
Water: 800ml
Milk: 850ml
Coffee: 76g
Cups: 9
```

## 🎓 Learning Concepts

This project teaches:

- **Object-Oriented Programming**
  - Class design
  - Encapsulation
  - Method creation
  - Object interaction

- **Data Management**
  - Dictionary handling
  - List operations
  - State management

- **Business Logic**
  - Transaction processing
  - Inventory management
  - Error validation

- **User Interface**
  - Input handling
  - Output formatting
  - Menu systems

## 🔧 Customization

### Add New Beverages
```python
# In menu_data.py
new_drink = {
    "water": 300,
    "milk": 50,
    "coffee": 20,
    "cost": 2.75
}
```

### Adjust Prices
```python
# Modify coin values or drink costs
COIN_VALUES = {"quarter": 0.25, "dollar": 1.00}
```

### Change Initial Resources
```python
# Modify startup inventory
initial_resources = {
    "water": 1000,
    "milk": 1000,
    "coffee": 100,
    "cups": 10
}
```

## 🚀 Future Enhancements

- [ ] Add espresso shots customization
- [ ] Implement loyalty rewards system
- [ ] Add beverage size options
- [ ] Create data persistence (save machine state)
- [ ] Add GUI with Tkinter
- [ ] Implement daily sales reports
- [ ] Add maintenance schedules
- [ ] Multi-currency support

## 🐛 Troubleshooting

### "Insufficient coins" error?
- Insert more money when prompted
- Check the price of selected drink

### "Not enough resources" error?
- Use `check_resources` command
- Request simpler drink or wait for restock
- Contact for machine maintenance

### Program crashes?
- Ensure Python 3.6+ is installed
- Check file paths are correct
- Verify all .py files are in same directory

## 📊 Statistics

- **Lines of Code**: ~300-400
- **Classes**: 3-4
- **Methods**: 15+
- **Time to Build**: ~3-4 hours

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create feature branch (`git checkout -b feature/NewFeature`)
3. Make improvements
4. Submit pull request

## 📝 License

MIT License - Feel free to use and modify for personal/educational purposes!

## 📚 Resources

- [Python Classes & Objects](https://docs.python.org/3/tutorial/classes.html)
- [Python Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
- [OOP Principles](https://realpython.com/python3-object-oriented-programming/)

## 👨‍💻 Author

**Chiru**
- GitHub: [@chiru0889](https://github.com/chiru0889)
- Focus: Python Learning & OOP Concepts

## 💬 Feedback

Found a bug or have suggestions?
- Open an GitHub issue
- Submit a pull request
- Reach out via GitHub

---

### ⭐ Support This Project
If you found this helpful, please **star** the repository!

**Made with ❤️ using Python**
