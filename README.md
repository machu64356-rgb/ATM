# ATM
my first code
class ATM:
    def _init_(self):
        self.balance = 0
        self.pin = "1234"

    def check_pin(self):
        pin = input("Enter your PIN: ")
        if pin == self.pin:
            return True
        else:
            return False

    def display_menu(self):
        print("\nATM Menu:")
        print("1. Check Balance")
        print("2. Deposit")
        print("3. Withdraw")
        print("4. Change PIN")
        print("5. Exit")

    def check_balance(self):
        print(f"Your balance is: {self.balance}")

    def deposit(self):
        amount = float(input("Enter amount to deposit: "))
        self.balance += amount
        print(f"Deposit successful. New balance: {self.balance}")

    def withdraw(self):
        amount = float(input("Enter amount to withdraw: "))
        if amount > self.balance:
            print("Insufficient balance.")
        else:
            self.balance -= amount
            print(f"Withdrawal successful. New balance: {self.balance}")

    def change_pin(self):
        old_pin = input("Enter old PIN: ")
        if old_pin == self.pin:
            new_pin = input("Enter new PIN: ")
            self.pin = new_pin
            print("PIN changed successfully.")
        else:
            print("Invalid old PIN.")

    def run(self):
        if self.check_pin():
            while True:
