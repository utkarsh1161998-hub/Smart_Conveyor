import asyncio
import random
import time

# --- SYSTEM CONFIGURATION ---
MOTOR_SPEED_LOW = 20    # Hz / percentage
MOTOR_SPEED_HIGH = 50   # Max throughput speed
JAM_DETECTION_TIMEOUT = 3.0  # Seconds allowed between sensors before triggering an alarm

class SmartConveyor:
    def __init__(self):
        self.motor_running = False
        self.motor_speed = 0
        self.emergency_stop = False
        self.item_count = { "Total": 0, "Sorted_Bin_A": 0, "Sorted_Bin_B": 0 }

    async def log(self, message):
        """Helper for clean timestamped logging"""
        print(f"[{time.strftime('%H:%M:%S')}] [Conveyor] {message}")

    async def set_motor_speed(self, speed):
        """Simulates controlling a VFD (Variable Frequency Drive)"""
        if self.emergency_stop:
            await self.log("CRITICAL: Cannot start motor, E-STOP is active!")
            return
        
        self.motor_speed = speed
        if speed > 0 and not self.motor_running:
            self.motor_running = True
            await self.log(f"Motor STARTED. Speed set to {speed}%")
        elif speed == 0 and self.motor_running:
            self.motor_running = False
            await self.log("Motor STOPPED (Idle Mode).")
        else:
            await self.log(f"Motor speed adjusted to {speed}%")

    async def trigger_diverter(self, bin_name):
        """Simulates a pneumatic piston sorting an item"""
        await self.log(f"--> ACTUATOR: Piston extended. Item sorted into {bin_name}")
        await asyncio.sleep(0.5) # Time for piston to extend/retract
        self.item_count[bin_name] += 1

    async def monitor_safety(self):
        """Background loop acting as a safety watchdog"""
        while True:
            # In real life, read a physical E-stop button pin
            if self.emergency_stop:
                await self.log("!!! EMERGENCY STOP DETECTED !!! Powering down instantly.")
                self.motor_running = False
                self.motor_speed = 0
                break
            await asyncio.sleep(0.1)

    async def process_item(self, item_id):
        """Tracks an individual package through the smart conveyor system"""
        self.item_count["Total"] += 1
        await self.log(f"New package #{item_id} detected at ENTRY sensor.")
        
        # 1. Adapt speed based on congestion (example of 'smart' power saving)
        await self.set_motor_speed(MOTOR_SPEED_HIGH)

        # 2. Simulate travel time to the Inspection Point
        start_time = time.time()
        await asyncio.sleep(1.2) 

        # Jam detection logic
        if (time.time() - start_time) > JAM_DETECTION_TIMEOUT:
            await self.log(f"CRITICAL: Jam detected for item #{item_id}!")
            self.emergency_stop = True
            return

        # 3. Smart Scan / Inspection Phase (e.g., RFID scan or Machine Vision result)
        # Simulating classification: 70% Bin A, 30% Bin B
        item_type = "Type_A" if random.random() > 0.3 else "Type_B"
        await self.log(f"SCANNER: Item #{item_id} classified as [{item_type}].")

        # 4. Sorting logic at the Diverter Point
        await asyncio.sleep(0.8) # Travel time from scanner to diverter
        if item_type == "Type_A":
            await self.trigger_diverter("Sorted_Bin_A")
        else:
            await self.trigger_diverter("Sorted_Bin_B")

        # 5. Exit Sensor
        await asyncio.sleep(0.5)
        await self.log(f"Item #{item_id} cleared EXIT sensor.")
        
        # Power-saving: If no items are close behind, drop speed to save energy
        if random.random() > 0.6: 
            await self.set_motor_speed(MOTOR_SPEED_LOW)

    async def simulate_production_line(self):
        """Simulates random arrivals of packages on the line"""
        await self.set_motor_speed(MOTOR_SPEED_LOW) # Start in low/ready state
        
        item_id = 100
        while not self.emergency_stop and item_id < 105: # Simulating 5 items
            item_id += 1
            # Run the item tracking concurrently so multiple items can be on the belt at once
            asyncio.create_task(self.process_item(item_id))
            
            # Random delay before the next package arrives (between 2 to 4 seconds)
            await asyncio.sleep(random.uniform(2.0, 4.0))

        # Wait a bit for the last items to clear before closing down
        await asyncio.sleep(5)
        await self.log(f"Shift Complete. Final Counts: {self.item_count}")

# --- RUN THE SYSTEM ---
async def main():
    conveyor = SmartConveyor()
    # Run the production line and safety watchdog side-by-side
    await asyncio.gather(
        conveyor.simulate_production_line(),
        conveyor.monitor_safety()
    )

if __name__ == "__main__":
    asyncio.run(main())
