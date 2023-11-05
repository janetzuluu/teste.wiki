import cv2
import numpy as np
import time
import picamera
import picamera.array

# Constants for calibration (replace with your values)
known_temperatures = [40, 50, 60]
pixel_values = [100, 150, 200]

# Define the calibration function
def apply_calibration(pixel_value):
    calibration_mapping = np.polyfit(pixel_values, known_temperatures, 1)
    temperature_celsius = np.polyval(calibration_mapping, pixel_value)
    temperature_fahrenheit = (temperature_celsius * 9 / 5) + 32
    return temperature_fahrenheit

# Create a Picamera object
camera = picamera.PiCamera()
camera.resolution = (640, 480)  # Adjust resolution as needed

# File to store temperature readings
temperature_log_file = 'temperature_log.csv'

# Open the log file in append mode
with open(temperature_log_file, 'a') as log_file:
    log_file.write("Timestamp,Temperature (Fahrenheit)\n")  # Write header

# Initialize a timer to read the temperature every 8 seconds
temperature_read_interval = 8  # seconds
last_temperature_read_time = time.time()

try:
    while True:
        # Capture a frame from the camera
        with picamera.array.PiRGBArray(camera) as output:
            camera.capture(output, 'rgb')
            frame = output.array

        # Calculate the average pixel value from the frame
        processed_pixel_value = np.mean(frame)

        # Calculate the estimated temperature in Fahrenheit
        estimated_temperature_fahrenheit = apply_calibration(processed_pixel_value)

        # Display the estimated temperature on the frame
        text = f"Estimated Temperature: {estimated_temperature_fahrenheit:.2f} °F"
        cv2.putText(frame, text, (20, 50), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)

        # Check if it's time to read the temperature and log the reading to the file
        if time.time() - last_temperature_read_time >= temperature_read_interval:
            timestamp = time.strftime("%Y%m%d%H%M%S")
            print(f"Temperature at {timestamp}: {estimated_temperature_fahrenheit:.2f} °F")

            # Log the temperature reading to the file
            with open(temperature_log_file, 'a') as log_file:
                log_file.write(f"{timestamp},{estimated_temperature_fahrenheit:.2f}\n")

            last_temperature_read_time = time.time()

        # Display the frame with the temperature information
        cv2.imshow("Temperature Measurement", frame)

        # Exit the loop by pressing the 'q' key
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

finally:
    # Release the camera and close the OpenCV window
    camera.close()
    cv2.destroyAllWindows()
