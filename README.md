# oop-assignment
design your own class
"""
Assignment 1: Design Your Own Class + Polymorphism Challenge
Author: Erickson Matheka
Date: 2025-08-31
"""

# -------------------------------
# 📱 Smartphone Class with Inheritance
# -------------------------------

class Smartphone:
    """A basic smartphone class"""

    def __init__(self, brand, model, storage):
        # Constructor to initialize attributes
        self.brand = brand
        self.model = model
        self.storage = storage

    def call(self, number):
        """Simulate making a phone call"""
        print(f"📞 Calling {number} from {self.brand} {self.model}...")

    def info(self):
        """Return phone details"""
        return f"{self.brand} {self.model} with {self.storage}GB storage"


class GamingPhone(Smartphone):
    """A gaming phone that inherits from Smartphone"""

    def __init__(self, brand, model, storage, gpu_power):
        # Call the parent constructor
        super().__init__(brand, model, storage)
        self.gpu_power = gpu_power

    def play_game(self, game_name):
        """Simulate playing a game with GPU power"""
        print(f"🎮 Playing {game_name} with {self.gpu_power} GPU power on {self.model}")


# -------------------------------
# 🎭 Polymorphism with Vehicles
# -------------------------------

class Car:
    def move(self):
        print("🚗 Driving on the road...")

class Plane:
    def move(self):
        print("✈️ Flying in the sky...")

class Boat:
    def move(self):
        print("🚤 Sailing on the water...")


# -------------------------------
# 🚀 Program Execution
# -------------------------------
if __name__ == "__main__":
    print("=== Assignment 1: Smartphone Class ===")
    phone1 = Smartphone("Samsung", "Galaxy S24", 256)
    print(phone1.info())
    phone1.call("0722334455")

    gaming_phone = GamingPhone("Asus", "ROG Phone 8", 512, "High")
    print(gaming_phone.info())
    gaming_phone.play_game("Call of Duty Mobile")

    print("\n=== Activity 2: Polymorphism with Vehicles ===")
    vehicles = [Car(), Plane(), Boat()]
    for v in vehicles:
        v.move()

