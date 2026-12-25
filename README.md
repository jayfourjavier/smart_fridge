# Smart Fridge Flutter Application

This project is a STEM senior high school project that aims to enhance the safety of food storage and reduce food waste by providing a smart solution for monitoring and managing the contents of a fridge. The hardware component of this project provides real-time status of common two-door vertical refrigerators (freezer temperature, fridge temperature, freezer door status, fridge door status), using a battery-operated ESP32 with two DS18B20 temperature sensors and two limit switches inside a 3D-printed enclosure and door trigger both with built-in neodymium magnets for easy and non-invasive installation. The ESP32 logs the door status in the database on change, while the temperature is logged every 10 minutes.

```txt
RTDB ROOT 
    | -- devices 
        |-- device_id (ESP32 MAC Address)
        |-- freezer_temp: float
        |-- fridge_temp: float
        |-- freezer_door_status: bool
        |-- fridge_door_status: bool
        |-- last_updated: timestamp
```

The software component of this project is a Flutter Android application that allows users to monitor the status of their fridge in real-time, receive notifications when the door is left open, and view historical temperature data. The application connects to a Firebase Realtime Database to retrieve and display the data logged by the ESP32.

Additionally, the application has "batch" features that allow users to create, edit, and delete food batches.

1. **Dashboard**
    - Real-time chiller temperature display.
    - Real-time freezer temperature display.
    - Chiller monitoring status.
    - Freezer monitoring status.
    - ESP32 connection status.
    - Last successful data update.
    - Total active inventory batches.
    - Number of batches requiring inspection.
    - Number of unresolved monitoring interruptions.
    - Quick access to batch records and notifications.
2. **QR Code Management**
    - Generate a unique QR code for every inventory batch.
    - Scan QR codes using the smartphone camera.
    - Print QR code labels.
    - Display batch information after scanning.
    - Record inventory IN (added to refrigerator/freezer).
    - Record inventory OUT (removed from refrigerator/freezer).
    - Automatically record date and time of inventory transactions.
    - Select the storage compartment (Chiller or Freezer).
    - Prevent duplicate or invalid transactions.
    - Confirm successful inventory recording.
3. **Batch Management**
    - Register new inventory batches, assign unique batch ID using MMDDYYYY-0001 format.
    - Edit batch information.
    - View all saved batches.
    - Search batches by ID or product name.
    - Filter batches by compartment.
    - View storage entry and removal timestamps.
    - Display current storage status.
    - View individual batch temperature-exposure history.
    - View cumulative recorded exposure.
    - View inspection priority.
    - Flag incomplete inventory records.
4. **Temperature Monitoring and History**
    - Display current chiller temperature.
    - Display current freezer temperature.
    - Continuously receive temperature readings from the ESP32.
    - Record timestamped temperature readings.
    - Display historical temperature graphs.
    - Select a date and time range.
    - Detect temperature excursions.
    - Record excursion start and end times.
    - Calculate excursion duration.
    - Maintain separate chiller and freezer records.
    - Display sensor disconnection or invalid readings.
5. **Temperature-Exposure Calculation**
    - Identify temperature excursions.
    - Match excursions with batch storage intervals.
    - Calculate exposure for each affected batch.
    - Accumulate exposure from repeated excursions.
    - Maintain separate exposure calculations for chiller and freezer.
    - Display cumulative exposure per batch.
    - Distinguish recorded exposure from unobserved periods.
    - Update exposure when new temperature records become available.
6. **Inspection Prioritization**
    - Automatically generate an inspection-priority list.
    - Rank batches based on predefined exposure criteria.
    - Display highest-priority batches first.
    - Identify batches with moderate recorded exposure.
    - Identify batches with no detected excursions.
    - Flag batches with incomplete inventory records.
    - Flag batches affected by monitoring interruptions.
    - Display the reason for each inspection recommendation.
    - Allow users to mark a batch as inspected.
    - Record inspection date and status.

    | Classification | Meaning |
    | --- | --- |
    | **Priority 1** | Highest recorded exposure based on predefined experimental criteria. |
    | **Priority 2** | Moderate recorded exposure requiring further review. |
    | **Priority 3** | No detected temperature excursion during the recorded storage period. |
    | **Verify Records** | Incomplete or questionable inventory information requiring verification. |
    | **Monitoring Gap** | Temperature exposure during an unobserved interval is unknown. |

7. **Notifications and Alerts**
    - Temperature excursion notification.
    - Extended temperature excursion notification.
    - High inspection-priority notification.
    - Power interruption notification.
    - Monitoring recovery notification.
    - Temperature sensor disconnection alert.
    - Door-opening notification.
    - Missing inventory transaction alert.
    - Monitoring data-gap notification.
    - Notification history.
8. **Settings and Data Management**
    - Configure chiller temperature threshold.
    - Configure freezer temperature threshold.
    - Configure excursion detection duration.
    - Configure temperature logging interval.
    - View ESP32 device information.
    - View sensor connection status.
    - Set notification preferences.
    - Export batch records.
    - Export temperature history.
    - Export inspection-priority reports.
    - Back up and recover stored records.
    - Provide administrator access or user accounts if needed.

## DONE

- flutter create smart_fridge
- dart pub global activate flutterfire_cli
- flutterfire configure --project=smart-fridge-12-2026
- adb connect 192.168.100.61:37457 - connected to 192.168.100.61:37457
- flutter run -d 192.168.100.61:37457
