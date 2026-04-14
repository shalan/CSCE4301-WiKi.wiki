# Proposal
* Abstract / Elevator Pitch: 
* Project Objectives & Scope: 
1. **RTOS Integration:** Deploy FreeRTOS with clearly separated tasks for: reminder scheduling, Bluetooth command handling, alert output (LED and buzzer) and logging.
2. **SysTick-Based Scheduling:** Implement a SysTick interrupt-driven timekeeping backbone that accurately tracks time and triggers medication reminder events at user-defined intervals.
3. **Bluetooth Command Interface (UART):** Accept and parse wireless commands over Bluetooth to allow users to: set or update pill reminder times,associate a reminder with a specific pill color, query the current schedule, retrieve the medication log
4. **Color-Coded LED Alerts (GPIO):** Upon a scheduled reminder firing, illuminate the LED color corresponding to the commanded pill color (e.g., Red LED → red pill compartment), guiding the patient to the correct medication.
5. **Buzzer Notification (GPIO)**: Sound a buzzer alert alongside the LED when a reminder triggers, with the alert persisting until acknowledged or timing out after a configurable window.
6. **Multi-Medication Support:** Support scheduling for at least 3 independent medications with distinct times and color mappings concurrently.
