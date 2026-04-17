from datetime import datetime

class VehicleType:
    BIKE = "BIKE"
    CAR = "CAR"
    TRUCK = "TRUCK"

class Vehicle:
    def __init__(self, license_plate, vehicle_type):
        self.license_plate = license_plate
        self.vehicle_type = vehicle_type

class ParkingSlot:
    def __init__(self, slot_id, slot_type):
        self.slot_id = slot_id
        self.slot_type = slot_type
        self.is_occupied = False

    def assign_vehicle(self):
        self.is_occupied = True

    def release_slot(self):
        self.is_occupied = False

class ParkingFloor:
    def __init__(self, floor_id):
        self.floor_id = floor_id
        self.slots = []

    def add_slot(self, slot):
        self.slots.append(slot)

    def get_available_slot(self, vehicle_type):
        for slot in self.slots:
            if not slot.is_occupied and slot.slot_type == vehicle_type:
                return slot
        return None

class Ticket:
    def __init__(self, ticket_id, vehicle, slot):
        self.ticket_id = ticket_id
        self.vehicle = vehicle
        self.slot = slot
        self.entry_time = datetime.now()

class PricingEngine:
    @staticmethod
    def calculate_fee(hours, vehicle_type):
        rates = {
            VehicleType.BIKE: 10,
            VehicleType.CAR: 20,
            VehicleType.TRUCK: 30
        }
        return hours * rates[vehicle_type]

class ParkingLot:
    def __init__(self, name):
        self.name = name
        self.floors = []
        self.tickets = {}

    def add_floor(self, floor):
        self.floors.append(floor)

    def park_vehicle(self, vehicle):
        for floor in self.floors:
            slot = floor.get_available_slot(vehicle.vehicle_type)
            if slot:
                slot.assign_vehicle()
                ticket = Ticket(f"T{len(self.tickets)+1}", vehicle, slot)
                self.tickets[ticket.ticket_id] = ticket

                print("\nParked Successfully")
                print(f"Slot        : {slot.slot_id}")
                print(f"Ticket ID   : {ticket.ticket_id}")
                print(f"Entry Time  : {ticket.entry_time.strftime('%H:%M:%S')}")
                return

        print("No slots available")

    def remove_vehicle(self, ticket_id):
        if ticket_id not in self.tickets:
            print("Invalid Ticket")
            return

        ticket = self.tickets[ticket_id]
        exit_time = datetime.now()

        duration_seconds = (exit_time - ticket.entry_time).seconds
        duration_minutes = duration_seconds // 60
        duration_hours = duration_seconds / 3600

        fee = PricingEngine.calculate_fee(duration_hours, ticket.vehicle.vehicle_type)

        ticket.slot.release_slot()

        print("\nVehicle Removed")
        print(f"Entry Time : {ticket.entry_time.strftime('%H:%M:%S')}")
        print(f"Exit Time  : {exit_time.strftime('%H:%M:%S')}")
        print(f"Duration   : {duration_minutes} min {duration_seconds % 60} sec")
        print(f"Fee        : {fee:.2f}")

        del self.tickets[ticket_id]


# ----------- Setup -----------
lot = ParkingLot("Smart Parking")

floor1 = ParkingFloor(1)
floor1.add_slot(ParkingSlot("S1", VehicleType.CAR))
floor1.add_slot(ParkingSlot("S2", VehicleType.BIKE))
floor1.add_slot(ParkingSlot("S3", VehicleType.TRUCK))

lot.add_floor(floor1)

# ----------- Menu System -----------
while True:
    print("\n====== Smart Parking System ======")
    print("1. Park Vehicle")
    print("2. Remove Vehicle")
    print("3. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        plate = input("Enter License Plate: ")
        vtype = input("Enter Type (BIKE/CAR/TRUCK): ").upper()

        if vtype not in [VehicleType.BIKE, VehicleType.CAR, VehicleType.TRUCK]:
            print("Invalid vehicle type")
            continue

        vehicle = Vehicle(plate, vtype)
        lot.park_vehicle(vehicle)

    elif choice == "2":
        ticket_id = input("Enter Ticket ID: ")
        lot.remove_vehicle(ticket_id)

    elif choice == "3":
        print("Thank you! Exiting...")
        break

    else:
        print("Invalid choice")
